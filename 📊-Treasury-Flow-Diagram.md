# Treasury Flow Diagram

This chart shows how USDC moves through the **MTYLD Vault** —  
from revenue deposits, to active treasury growth, to user redemptions and protocol fees.

```mermaid
flowchart LR
  A["HVAC job revenue (off-chain profit)"]
  B["Owner injects USDC via injectRevenue()"]
  C["Pending revenue queue (locked during navDelaySec)"]
  D["applyPendingRevenue()"]
  E["Active treasury (treasuryActiveUSDC)"]
  F["User redemption (redeem) burns MTYLD"]
  G["USDC returned to user"]
  H["Protocol fee sent to feeRecipient()"]
  I["Optional emergency rescue (whitelisted token only)"]

  A --> B
  B --> C
  C -- "Wait navDelaySec" --> D
  D --> E
  E --> F
  F --> G
  E --> H
  E --> I

🧭 Explanation
<html>
<body>
<!--StartFragment--><html><head></head><body>
Step | Action | Description
-- | -- | --
A → B | injectRevenue() | Owner deposits verified HVAC revenue (USDC) into vault
B → C | Pending queue | Funds are time-locked until NAV delay expires
C → D → E | applyPendingRevenue() | Moves pending funds into the active treasury (NAV increases)
E → F → G | redeem() | Users burn MTYLD and receive their proportional USDC
E → H | setFees() | A small fee (if configured) is sent to the feeRecipient wallet
E → I | executeRescue() | Only for recovering mis-sent tokens on whitelist

</body></html><!--EndFragment-->
</body>
</html>
