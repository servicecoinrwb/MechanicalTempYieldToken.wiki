# Owner Guide (Mechanical Temp DAO)

### 🧾 Revenue Management

#### ➕ Inject Revenue
- Call `injectRevenue(usdcAmount)`
- Transfers real HVAC profits into pending queue
- Sets unlock time: `block.timestamp + navDelaySec`

#### ✅ Apply Pending
- Call `applyPendingRevenue()` after unlock time
- Moves funds into active treasury and raises NAV

---

### ⚙️ Fee Management
- `setFees(mintFeeBps, redeemFeeBps, recipient, roundUp)`
  - Example: 50 = 0.5% fee
  - `roundUp = true` ensures fee is rounded upward
- `feeRecipient()` shows current wallet receiving protocol fees

---

### 🕹 Guarded Launch
- `setGuardedLaunch(true)` → enable whitelist mode
- `setWhitelist(address, true)` → allow specific wallets to mint

---

### ⏳ Epoch Management
- `beginEpochClose()` → temporarily disable mint/redeem (maintenance)
- `endEpochClose()` → resume normal operation

---

### 🧮 NAV Delay
- `setNavDelay(seconds_)` to define how long queued revenue must wait before applying.
