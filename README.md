# arc-gotchas

Verified engineering notes, pitfalls, and testing patterns for building consumer
financial applications on **Arc** (Circle's Layer 1 where USDC is the native gas
token).

Every entry below is marked **VERIFIED** (measured live on Arc Testnet, chain ID
`5042002`) or **REASONED** (strongly inferred, pending an explicit live probe).
Compiled by the [Weself](https://github.com/Weself-ux) engineering team.

## Quick Reference — Arc Testnet (`5042002` / `0x4CEF52`)

| Component | Address / Value | Notes |
|---|---|---|
| RPC | `https://rpc.testnet.arc.network` | Public RPC rate-limits and rejects wide `eth_getLogs` |
| Explorer | `https://testnet.arcscan.app` | Blockscout-based |
| USDC ERC-20 (6 dp) | `0x3600000000000000000000000000000000000000` | **Has bytecode** (`SafeERC20` works) |
| USDC Precompile | `0x1800000000000000000000000000000000000000` | **No bytecode** (causes fork `StackUnderflow`) |
| `callFrom` Precompile | `0x1800000000000000000000000000000000000003` | Access-controlled (`callFrom(address,address,bytes)` = `0x1595ec0b`) |
| System `Transfer` Emitter (18 dp) | `0xfffffffffffffffffffffffffffffffffffffffe` | EIP-7708 native transfer logs |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` | Verified for EOA, plain contract, and Circle SCA |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | Standard Multicall3 |
| `Multicall3From` | `0x522fAf9A91c41c443c66765030741e4AaCe147D0` | Preserves `msg.sender` via `callFrom`; `aggregate3Value` absent |
| Memo | `0x5294E9927c3306DcBaDb03fe70b92e01cCede505` | ABI unpublished; do not integrate on a guess |
| Seeded Blocklisted Test Address | `0x70997970C51812dc3A010C7d01b50e0d17dc79C8` | Holds funds, still rejected at gas estimation |

---

## 1. 18-Decimal Native vs 6-Decimal ERC-20 Share One Ledger (**VERIFIED**)

- Native USDC (`msg.value`, plain sends, `eth_getBalance`) uses **18 decimals**.
- The ERC-20 interface at `0x3600000000000000000000000000000000000000` (`transfer`, `transferFrom`, `balanceOf`, Permit2) uses **6 decimals**.
- **Both refer to the exact same balance on one shared ledger.** `SCALE = 1e12`.
- Mixing them is a `1e12` error ($1 becomes $1,000,000,000,000 or $0.000000000001). Always convert through a single checked helper (`to6` reverting on remainder, `to6Floor` only when intentional truncation is required, `to18` for exact scale-up).
- **Never assert a contract's own USDC balance** (e.g. `assert(balanceOf(this) == 0)`): because native and ERC-20 share one ledger, anyone can donate dust via native value (or `SELFDESTRUCT`/transfer) and permanently brick an immutable contract.
- **`receive() external payable {}` is NOT dead code on an ERC-20 vault:** plain native USDC sent to a vault raises the same shared balance that `IERC20(USDC).balanceOf(address(this))` reads. Conversely, if a contract must reject stray value sends, omit `receive()` and `fallback()`.

## 2. Dual `Transfer` Log Emitters (**VERIFIED**)

| Transfer Type | Logs Emitted |
|---|---|
| **ERC-20** (`transfer`, `transferFrom`, Permit2) | **TWO logs:** system emitter `0xffff…fffe` (18 dp) **AND** ERC-20 `0x3600…0000` (6 dp) |
| **Native** (`msg.value`, plain send) | **ONE log:** system emitter `0xffff…fffe` (18 dp) only |

- Filtering an indexer on `0x3600…0000` cleanly deduplicates ERC-20 transfers, **but silently misses every native transfer** (including `payable` inbound contract calls).
- For product triggers, subscribe to your own contract events rather than raw `Transfer` logs. For balance reconciliation or treasury auditing, account for both emitters.

## 3. Blocklisted Addresses Cannot Originate Any Transaction (**VERIFIED**)

- Sending a transaction *from* Arc's seeded blocklisted address `0x70997970C51812dc3A010C7d01b50e0d17dc79C8` (which holds >13 USDC) fails immediately at gas estimation with **`-32603: Blocked address`**.
- **Why:** Gas is paid in USDC, so paying gas is a transfer from a blocked origin.
- **Consequences for `PullPayment`:**
  - Push-with-pull-fallback (`_payOrCredit`) is **not** a self-recovery escape hatch for a blocklisted user — a blocked user cannot call `withdrawClaimableTo` or any other function.
  - What `PullPayment` actually guarantees is **isolation and preservation**: one blocked recipient never reverts a multi-recipient batch, and their owed balance is preserved attributable on-chain until the block lifts (never add an operator-claim path in a non-custodial contract). `withdrawClaimableTo(to)` still serves non-blocklist push failures or users routing funds to a second address.
  - Long-term recourse for permanently locked/deceased accounts requires an explicit user-nominated beneficiary / dead-man's-switch pattern, not an admin override.
- **The `sweepDust` blocklist trap:** Never gate a cleanup or finalisation function (such as `sweepDust()`) on `claimable[addr] == 0` for every participant. One blocklisted participant can never claim, permanently wedging `sweepDust()`.
- **Mock fidelity:** Your local `MockUSDC` must model **blocked recipient only**. Modeling a blocked sender inside `transfer()` lets tests prank a blocked address calling `withdrawClaimableTo()` — a scenario Arc forbids at the protocol layer.
- Arc USDC **reverts** on failed transfers; it never returns `false`.

## 4. Foundry Fork Tests Cannot Execute USDC Transfers (**VERIFIED**)

- `0x3600…0000` has bytecode (`SafeERC20` does not revert `AddressEmptyCode`), **but it delegates to the precompile at `0x1800…0000`, which has NO bytecode.**
- Any Foundry fork test (`forge test --fork-url ...`) or local `anvil` fork attempting a USDC transfer dies with **`StackUnderflow`**.
- **Testing standard:** Use a local `MockUSDC` (supporting EIP-3009 + recipient-only blocklist) via constructor injection or `vm.etch` for unit/fuzz tests, and verify real token/SCA/precompile behaviour with live `cast send` on Arc Testnet.
- Note: Do not write tests expecting an etched `MockUSDC` to simulate the shared native/ERC-20 ledger — an etched mock has isolated storage. Native-to-ERC-20 sweeps must be probed live.

## 5. `Multicall3From`, `callFrom`, and Circle UCW Batching (**VERIFIED** / **REASONED**)

- Circle User-Controlled Wallets (UCW) `POST /v1/w3s/user/transactions/contractExecution` **does not batch** multiple calls natively (Developer-Controlled Wallets do).
- **`Multicall3From`** (`0x522fAf9A91c41c443c66765030741e4AaCe147D0`) routes `aggregate3` subcalls through the `callFrom` precompile (`0x1800…0003`), **preserving the original `msg.sender`** inside target contracts (**VERIFIED** live). This collapses `USDC.approve` + `Permit2.approve` + `registerRule` into a single user approval challenge even when `registerRule` requires `msg.sender == user`.
- **`aggregate3Value` is absent** on `Multicall3From` (**VERIFIED**): no native value can be routed through it. Use it for approvals and non-payable ERC-20 / contract calls only.
- **`callFrom` access control:** Calling `0x1800…0003` directly from an unauthorized address reverts with `unauthorized caller` (**VERIFIED**).
- **Open pre-mainnet probe (REASONED, not yet verified):** We have verified that an unauthorized caller is rejected, but have **not** yet run the adversarial spoof test (calling `Multicall3From` or an authorized caller attempting to spoof an arbitrary `from` address). Treat `msg.sender` as an authorization primitive, never assert `msg.sender == tx.origin`, and run a live recorder spoof probe before mainnet.

## 6. EIP-2612, EIP-3009, Permit2, and Circle SCA Wallets (**VERIFIED**)

- **Both EIP-2612 and EIP-3009 are present** on Arc USDC (`DOMAIN_SEPARATOR`, `nonces`, `authorizationState` verified live). Use `receiveWithAuthorization` (enforces `msg.sender == to`) rather than `transferWithAuthorization` to prevent mempool front-running.
- **Permit2 works** for EOAs, plain contracts, and Circle SCAs (`transferFrom`, `lockdown()` revocation, and expiry all verified live; revoked/expired pulls revert at gas estimation). Circle SCA pull overhead was only +12 gas over a plain contract.
- **Circle SCAs accept plain native USDC:**
  - Undeployed SCA: accepts native USDC at 21,000 gas (deploys lazily on its first outbound UserOp).
  - Deployed SCA (`circle_6900_singleowner_v3` ERC-1967 proxy): accepts native USDC at 25,891 gas (**VERIFIED**).
- **ERC-20 `safeTransfer` to a contract with no `receive()` succeeds** on Arc (**VERIFIED**).
- **ECDSA `ecrecover` breaks for all Circle SCA/UCW users:** Use on-chain registration (`msg.sender == user`) or ERC-1271 (`SignatureChecker.isValidSignatureNow`) wherever signatures are unavoidable.
- **No signup-time approvals for fresh SCAs:** An SCA's first outbound transaction pays for its own lazy deployment in USDC, so an unfunded wallet at signup cannot sign an approval. Gate approval flows on a funded wallet (or sponsor with Gas Station).
- **Circle DCW `accountType` defaults to EOA:** Explicitly pass `accountType: "SCA"` if you need a smart account; leave high-throughput treasury wallets as EOA.
- **Blockscout indexing for SCAs:** SCA transfers appear in Blockscout `tokentx`, **not** `txlist` (because they execute via ERC-4337 EntryPoint).

## 7. Circle Paymaster Is a No-Op on Arc (**VERIFIED**)

- Circle Paymaster lets users pay gas in USDC on chains where USDC is *not* the native gas token. On Arc, **USDC already is the native gas token** — a user with zero USDC cannot use Paymaster either.
- **Practical pattern on Arc:**
  - Keep a small user gas reserve (e.g. clamp auto-save ≤ 50% and reserve ≥ 0.1 USDC in keepers; enforce a ~$0.05 checkout gas reserve) so users never sweep themselves to zero and lose access to `revokeRule` or dispute actions.
  - For gasless UX (zero-balance onboarding or zero-balance dispute actions), evaluate **Circle Gas Station** (developer-sponsored gas for Circle SCAs, +5% fee; verify Arc mainnet availability before committing).

## 8. RPC, Finality, Checksums, CREATE2 & Tooling Traps (**VERIFIED**)

- **Public RPC `eth_getLogs` chunk limits:** Wide ranges fail with `Request exceeds defined limit`. 500-block chunks fail; **50-block chunks work**. Keepers and indexers should implement a catch-up block cap on public RPC and move to a dedicated WSS/managed provider (e.g. Alchemy) before mainnet.
- **Deterministic instant finality:** No reorgs and no confirmation lag needed on Arc.
- **Floating gas price:** Observed `effectiveGasPrice` floats slightly around ~21 gwei (e.g. 21.00–21.026 gwei). Benchmark and report **gas units** as the stable figure; quote USDC cost only alongside the observed gas price.
- **EIP-55 checksum hazard:** Foundry's `cast` accepts invalid mixed-case addresses without error, while `ethers.getAddress()` and `viem` strict mode throw at runtime. Always validate every canonical address against EIP-55 keccak checksums in CI.
- **CREATE2 vault squatting:** Never derive a deterministic vault clone salt from `userId` or `groupId` alone with a caller-supplied owner/admin — anyone can front-run deployment and permanently squat the address. Always put the owner inside the salt via `keccak256(abi.encode(id, owner))` (never `encodePacked`), gate `ensureVault` behind a `bind` check (`NotBound`), and if `bind` stores caller-supplied terms, **predict only after bind** and read terms back before sharing the address.
- **Foundry `forge create --constructor-args` is variadic:** Place `--constructor-args ...` **last** on the command line, or it swallows flags like `--broadcast` and `--interactive`.
- **Foundry `forge inspect ... abi` defaults to an ASCII table:** Always pass **`--json`** and parse-validate the generated ABI file (`JSON.parse`), rather than grepping for function names.
- **Solc NatSpec `@word` trap:** Never write scoped package names like `@weself/core` inside a `/** ... */` or `///` NatSpec block — `solc` parses `@weself` as an invalid documentation tag and fails compilation. Use plain `/* ... */` comments or drop the `@`.
