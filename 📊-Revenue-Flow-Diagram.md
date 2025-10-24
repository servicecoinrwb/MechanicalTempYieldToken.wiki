flowchart LR
  A["HVAC job completed"]
  B["DAO receives revenue in USDC"]
  C["injectRevenue()"]
  D["Vault pending revenue queue"]
  E["applyPendingRevenue()"]
  F["Active treasury increases"]
  G["NAV per MTYLD rises"]
  H["User token value grows"]

  A --> B
  B --> C
  C --> D
  D -- "Wait navDelaySec" --> E
  E --> F
  F --> G
  G --> H
