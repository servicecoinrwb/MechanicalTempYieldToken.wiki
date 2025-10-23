# How It Works

The MTYLD Vault is a **Net Asset Value (NAV)** protocol with time-delayed revenue injection.

---

### 🔁 Lifecycle

1. **Minting**
   - Users deposit USDC and receive MTYLD tokens at current NAV.
   - The mint fee (if enabled) is sent to the fee recipient.

2. **Revenue Queue**
   - The owner injects business revenue via `injectRevenue(usdcAmount)`.
   - USDC is locked as `pendingRevenueUSDC` for a set duration (`navDelaySec`).

3. **Apply Pending**
   - After delay, anyone calls `applyPendingRevenue()`.
   - The pending amount becomes part of `treasuryActiveUSDC`.
   - NAV increases proportionally.

4. **Redemption**
   - Users burn MTYLD tokens and receive USDC back based on the current NAV.
   - Redeem fee (if enabled) goes to fee recipient.

---

### 🧮 NAV Formula

\[
\text{NAV} = \frac{\text{Treasury Active USDC}}{\text{Total Supply (MTYLD)}}
\]

If `applyPendingRevenue()` adds 20% more USDC to the treasury, the token price rises by 20%.

---

### ⏱ NAV Delay

Prevents front-running by enforcing a waiting period before revenue becomes active.  
Default is **1 hour**, but can be adjusted via `setNavDelay(seconds_)`.
