# Developer Reference

### Core Functions

| Function | Description |
|-----------|--------------|
| `pricePerToken()` | Returns NAV per MTYLD (1e18 precision) |
| `previewMint(uint256)` | Returns MTYLD output for given USDC input |
| `previewRedeem(uint256)` | Returns USDC output for given MTYLD input |
| `mint(uint256 usdc, uint256 minOut)` | Mint new MTYLD tokens |
| `redeem(uint256 mtyld, uint256 minOut)` | Redeem back to USDC |
| `injectRevenue(uint256)` | Queue new business revenue |
| `applyPendingRevenue()` | Activate queued revenue |
| `setFees(...)` | Configure protocol fee |
| `setGuardedLaunch(bool)` | Toggle whitelist mode |

---

### Events

- `Minted(user, usdcIn, mtyldOut, price)`
- `Redeemed(user, mtyldIn, usdcOut, price)`
- `RevenueQueued(from, usdcAmount, releaseAt)`
- `RevenueApplied(appliedUSDC, newPrice)`
- `FeesUpdated(...)`
- `EpochCloseSet(closing)`

---

### ERC20 Compatibility
MTYLD fully supports:
- `balanceOf`
- `transfer`
- `approve`
- `transferFrom`
- `totalSupply`
- `decimals`
