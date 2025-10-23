# FAQ

### ❔ What backs MTYLD?
Each MTYLD token is backed by verified HVAC job profits deposited as USDC into the vault.

### ❔ Can anyone inject revenue?
No. Only the owner (Mechanical Temp DAO wallet) can call `injectRevenue()`.

### ❔ What prevents manipulation?
Revenue is delayed (`navDelaySec`) before it affects NAV, preventing front-running.

### ❔ Can I see all vault activity?
Yes — all events are visible on Arbiscan, and future dashboards will pull directly via the subgraph.

### ❔ What happens if USDC is stuck?
The contract includes a rescue function with whitelist protection and a delay to ensure safe recovery of mis-sent tokens.
