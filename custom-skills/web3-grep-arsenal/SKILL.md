---
name: web3-grep-arsenal
description: First-30-minutes surface map for a new Solidity target — 10 copy-paste grep blocks (access control, reentrancy, oracle, arithmetic, input validation, token handling, ERC4626, proxy/upgrade, signatures, state completeness), tier-ranked, plus protocol-specific and 2025 patterns. Use at the start of any smart-contract hunt, before deep code review. Adapted from Agentic-Bug-Hunter web3/03-grep-arsenal (awarexone, MIT).
---

# Web3 Grep Arsenal — First 30 Minutes of a New Target

> **Provenance:** adapted from Agentic-Bug-Hunter `web3/03-grep-arsenal.md`
> (awarexone/Agentic-Bug-Hunter, MIT; built from 2,749 Immunefi reports +
> 681 DeFiHack reproductions). Pure grep methodology — no tool install, no
> execution against a live target, local source only. Run against the cloned
> contract source, never against a deployment you don't own.
> Complements `solidity-bounty-audit` / `foundry-fork-poc` / `defi-attack-patterns`.

## Process

1. Run ALL 10 blocks below (~5 min). Collect results in a notes file.
2. Tier-rank the hits (see Tier System).
3. **Pass 1: READ everything, DON'T investigate yet.**
4. **Pass 2: deep-dive Tier 1 + Tier 2 items only.**

## Tier System

- **Tier 1** — Near privileged code, external calls, or state changes with no
  guards → investigate first.
- **Tier 2** — Interesting patterns that need context before judging →
  investigate after Tier 1.
- **Tier 3** — Informational only (docs, test files, comments) → skip unless
  Tier 1+2 exhausted.

## The 10 grep blocks (run in `src/`, `*.sol`)

### Block 1 — Access Control
```bash
grep -rn "tx\.origin" src/ --include="*.sol"
grep -rn "msg\.sender == owner\b" src/ --include="*.sol"
grep -rn "modifier only" src/ --include="*.sol" -A5
grep -rn "onlyOwner\|onlyAdmin\|onlyRole" src/ --include="*.sol" | wc -l
grep -rn "def admin_\|router\..*admin\|function.*[Aa]dmin" src/ --include="*.sol"
```
Red flags: `tx.origin` for auth → T1 (phishing). Modifier uses
`if (condition) { _; }` without else → T1 (silent bypass — function still
executes for unauthorized callers). `onlyOwner` count << total external
functions → likely missing guards on siblings.

### Block 2 — Reentrancy
```bash
grep -rn "\.call{value\|\.call(" src/ --include="*.sol"
grep -rn "\.transfer(\|\.send(" src/ --include="*.sol"
grep -rn "safeTransfer\|safeTransferFrom" src/ --include="*.sol"
grep -rn "onERC721Received\|onERC1155Received\|tokensReceived" src/ --include="*.sol"
grep -rn "nonReentrant\|ReentrancyGuard" src/ --include="*.sol"
```
Red flags: `.call{value:}` / `safeTransfer` BEFORE state updates → T1 (CEI
violation). `onERC721Received`/`onERC1155Received` hooks present → check for
reentrancy path. External calls present but `nonReentrant` missing → verify
CEI is followed.

### Block 3 — Oracle / Price
```bash
grep -rn "slot0\b" src/ --include="*.sol"
grep -rn "getReserves()" src/ --include="*.sol"
grep -rn "latestRoundData\|latestAnswer" src/ --include="*.sol"
grep -rn "updatedAt" src/ --include="*.sol"
grep -rn "block\.timestamp" src/ --include="*.sol" | grep -v "//\|test\|Test" | head -20
```
Red flags: `slot0()` for price → T1 (Uniswap V3 spot, flash-loan manipulable).
`getReserves()` for price → T1 (V2 spot). `latestRoundData` without
`updatedAt` check → T1 (stale Chainlink). `latestAnswer` → T1 (deprecated,
no round validation).

### Block 4 — Arithmetic / Math
```bash
grep -rn "unchecked {" src/ --include="*.sol"
grep -rn "/ \|/=" src/ --include="*.sol" | grep -v "//\|test\|Test" | head -30
grep -rn "mulDiv\|FullMath\|PRBMath" src/ --include="*.sol"
grep -rn "\* 10\*\*\|* 1e18\|* WAD\|* RAY" src/ --include="*.sol"
```
Red flags: `unchecked {}` blocks → verify each manually (Solidity 0.8+
unwraps here). Division before multiplication (`a / b * c`) → precision
loss. `/ 1e18` in a contract handling 6-decimal tokens → decimal mismatch.

### Block 5 — Input Validation
```bash
grep -rn "address(0)\b" src/ --include="*.sol"
grep -rn "require.*length\|\.length ==" src/ --include="*.sol"
grep -rn "delegatecall" src/ --include="*.sol"
grep -rn "abi\.decode\|abi\.encodePacked" src/ --include="*.sol" | head -20
```
Red flags: `delegatecall` with user-controlled target → T1 (arbitrary code
execution). `abi.decode` on user calldata without length validation → T1.
Array params in batch functions without dedup check → T1 (double-count).

### Block 6 — Token Handling
```bash
grep -rn "IERC20\.\|ERC20\." src/ --include="*.sol" | grep "transfer\b\|transferFrom\b"
grep -rn "SafeERC20\|safeTransfer\b" src/ --include="*.sol" | head -10
grep -rn "balanceOf(address(this))" src/ --include="*.sol"
grep -rn "permit(" src/ --include="*.sol" | grep -v "//\|IERC20Permit"
grep -rn "try.*permit\|catch.*permit" src/ --include="*.sol"
```
Red flags: `token.transfer()` without `SafeERC20.safeTransfer()` → T1
(return unchecked, fails silently on old USDT). `balanceOf(address(this))`
for pricing/shares → T1 (donation attack). `permit()` without try/catch → T2
(frontrun DoS possible).

### Block 7 — ERC4626 / Vault
```bash
grep -rn "totalAssets\|convertToShares\|previewDeposit\|previewMint" src/ --include="*.sol"
grep -rn "_decimalsOffset\|decimalsOffset\|virtual_shares\|dead.*shares" src/ --include="*.sol"
grep -rn "shares.*supply\|totalSupply\|mint.*shares" src/ --include="*.sol" | head -20
```
Red flags: ERC4626 present but `_decimalsOffset()` NOT present → T1 (first
depositor inflation). `totalAssets()` uses `balanceOf(address(this))` → T1
(donation attack). `mint()`/`deposit()` without the same validation path → T1
(MetaPool bug: mint skipped receipt check).

### Block 8 — Proxy / Upgradeable
```bash
grep -rn "_authorizeUpgrade\|upgradeTo\|upgradeToAndCall" src/ --include="*.sol"
grep -rn "initialize(" src/ --include="*.sol" | grep -v "//\|test\|Test"
grep -rn "_disableInitializers\|initializer\b\|Initializable" src/ --include="*.sol"
grep -rn "StorageSlot\|ERC1967\|TransparentProxy\|UUPSUpgradeable" src/ --include="*.sol"
```
Red flags: `_authorizeUpgrade()` without `onlyOwner`/role check → T1 (anyone
can upgrade). `initialize()` without `initializer` modifier → T1
(re-initialization). Proxy present but `_disableInitializers()` NOT in impl
constructor → T1 (implementation attackable).

### Block 9 — Signature / Replay
```bash
grep -rn "ecrecover\|ECDSA\.recover" src/ --include="*.sol"
grep -rn "chainId\|block\.chainid\|DOMAIN_SEPARATOR" src/ --include="*.sol"
grep -rn "nonces\[" src/ --include="*.sol"
grep -rn "keccak256.*abi\.encode" src/ --include="*.sol" | head -20
```
Red flags: `ecrecover` present but `chainId`/`DOMAIN_SEPARATOR` NOT present →
T1 (cross-chain replay). `ecrecover` without nonce → T1 (same-chain replay).
`ecrecover` return not checked against `address(0)` → T1 (invalid sigs succeed).

### Block 10 — State Completeness / Access
```bash
grep -rn "grantRole\|revokeRole\|hasRole" src/ --include="*.sol"
grep -rn "bytes32.*ROLE\s*=" src/ --include="*.sol"
grep -rn "function.*migrate\|function.*batch.*stake\|function.*multiStake" src/ --include="*.sol" -A10
grep -rn "} catch" src/ --include="*.sol" -A5 | grep -A5 "revert\|Error"
grep -rn "cached\|_cache\|lastKnown\|storedBalance" src/ --include="*.sol"
```
Red flags: role defined but `grantRole()` for that role NOT found anywhere → T1
(role permanently empty). Array function: `flag = true` OUTSIDE/AFTER loop → T1
(empty array bypass). `} catch { revert }` on critical path → T2 (liveness DoS
if external changes). Cache var initialized to 0 with no first-access guard → T1
(uninitialized cache).

## Protocol-specific patterns (after the 10 blocks)

- **Yield aggregator** (Yearn/Beefy-style): `cumulativeReward|rewardPerShare|
  accRewardPerShare`, `harvestCooldown|canHarvest|performHarvest|_harvest`,
  `totalDeposited|totalPrincipal` — does cumulativeReward always update before
  the user checkpoint?
- **Lending** (Aave/Compound-style): `collateral|borrow|liquidat`,
  `healthFactor|isSolvent|isLiquidatable`, `interest.*accrual|accrueInterest|
  indexIncrease`, `amplification|A_PARAMETER|getA()` — oracle manipulation?
  interest accrual order correct?
- **AMM/DEX**: `getReserves|reserve0|reserve1`, `slot0|sqrtPriceX96|tick`,
  `K\s*=|invariant|_invariant`, `amountOutMin|minAmountOut|deadline` — spot
  price used for any security decision? Missing slippage?
- **Staking/restaking**: `epoch|currentEpoch|lastEpoch|epochId`,
  `unstake|migrate|slash|jailValidator`, `validatorIds|stakeIds|delegateIds` —
  can the same ID be passed twice? Empty array skips state reset?
- **ZK/proof contracts**: `verifyProof|IVerifier|publicInputs`,
  `return true` near verify/proof, `require.*inputs[0]|rangeCheck|MAX_BALANCE` —
  are public inputs range-checked after proof verification?

## 2025 new-pattern scans (run after the 10 blocks)

- ERC4626 near-empty vault: `totalAssets` + `balanceOf` in the same function
  → donation attack risk.
- EIP-2612 permit frontrun DoS: `permitAndDeposit|permitAndStake|permitAndBorrow`
  without `try.*permit|catch.*permit` → DoS possible.
- Decimal mismatch: `/ 1e18|/ WAD` WITHOUT `decimals()` in the same function.
- Uninitialized cache: `uint256.*cached|uint128.*cached|int256.*cached`.
- Empty array bypass: `= true;` with a `for.*calldata` loop above it
  (flag set AFTER a loop that can be empty).
- Streaming precision: `rewardPerSecond|ratePerSecond|flowRate|perSecond` with
  `uint128.*reward|uint96.*rate` → overflow risk over long periods.
- Withdrawal queue invariant: `.queued|.claimable|.claimed` — `claimed <=
  claimable <= queued` must hold on ALL update paths.
- Cross-chain signature reuse: `keccak256.*abi.encodePacked|ECDSA.recover`
  WITHOUT `chainId|block.chainid`.
- try/catch DoS liveness: `} catch` followed by `revert|IncompatibleAdapter`.
- Nullifier timing (Worldcoin-style): `nullifiers[...] = true|nullifierUsed[`
  marked BEFORE the action → frontrun can permanently DoS the identity.

## Specific bug-pattern searches

- **Silent modifier:** `grep -rn "modifier only" src/ --include="*.sol" -A10 | grep -A10 "if ("`
  — correct: `require(condition, "msg"); _;` — bug: `if (condition) { _; }` (no else).
- **Tautology:** `grep -rn "require(" src/ --include="*.sol" | grep "\b\(\w\+\) == \1\b"`
  — e.g. `require(a == a, ...)` always passes.
- **Same-role count mismatch:** count `onlyRole` uses vs `grantRole(` calls —
  more uses than grants = some roles may never be granted.
- **Accounting, balance vs tracked:** `balanceOf(address(this))` vs
  `totalDeposited|totalPrincipal|_balance` — raw balanceOf for pricing AND a
  separate tracked total → donation attack.

## What NOT to do

- Do not treat a grep hit as a finding — every Tier 1 hit still needs a
  Foundry PoC + the 7-question gate + `validate-before-report` (Q6/Q7/Q8)
  before any draft.
- Do not run these greps against a deployment or live chain — local source only.
- Do not copy the whole upstream `web3/` directory into our skills — this
  condensed arsenal is the adoptable part; the full 8,150-line reference stays
  in `~/workspace/bug-bounty-reports/agentic-bug-hunter/web3/`.
