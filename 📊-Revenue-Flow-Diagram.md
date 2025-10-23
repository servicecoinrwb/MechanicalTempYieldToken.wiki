# Revenue Flow Diagram

```mermaid
flowchart LR
    A[HVAC Job Completed] --> B[DAO Receives Revenue in USDC]
    B --> C[injectRevenue()]
    C --> D[Vault Pending Revenue Queue]
    D -->|Wait navDelaySec| E[applyPendingRevenue()]
    E --> F[Active Treasury Increases]
    F --> G[NAV (Price per MTYLD) Rises]
    G --> H[User Token Value Grows]
