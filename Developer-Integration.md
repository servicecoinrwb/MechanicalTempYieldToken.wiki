# 🧑‍💻 Developer Integration
### Building on MechanicalTempYieldToken (MTYLD)

---

## 📦 Contract Details
- **Network:** Arbitrum One  
- **Contract:** [`0xae2C05f01DBCC6C8AF40EbFA3339Af10dbECdFD0`](https://arbiscan.io/address/0xae2C05f01DBCC6C8AF40EbFA3339Af10dbECdFD0)  
- **Token Symbol:** MTYLD  
- **Decimals:** 18  

---

## 🔗 ABI Access
Developers can retrieve the verified ABI from Arbiscan or import it directly into front-end apps or subgraphs.

---

## 🧩 Key Functions
```solidity
function proposeMint(uint256 grossYield, string calldata description) external;
function executeMint(uint256 proposalId) external;
function buyTokens(uint256 usdcAmount, uint256 minTokensOut) external;
function redeem(uint256 tokenAmount, uint256 minUsdcOut) external;
function payoutWorkOrder(uint256 workOrderId, uint256 amountPaidBack) external;
function proposeFeeChange(uint256 newFee) external;
function executeFeeChange() external;
function pause() external;
function unpause() external;
