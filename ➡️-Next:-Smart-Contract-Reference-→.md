
---

### **4️⃣ Contract-Reference.md**

```markdown
# 📜 Smart Contract Reference
### MechanicalTempYieldToken (MTYLD)

---

## 🔍 Contract Overview
- **Network:** Arbitrum One  
- **Contract:** [`0xae2C05f01DBCC6C8AF40EbFA3339Af10dbECdFD0`](https://arbiscan.io/address/0xae2C05f01DBCC6C8AF40EbFA3339Af10dbECdFD0)  
- **Payment Token:** USDC (`0xaf88d065e77c8cC2239327C5EDb3A432268e5831`)  
- **Standard:** ERC-20 w/ custom DeFi logic  
- **Language:** Solidity ^0.8.24  
- **Dependencies:** OpenZeppelin SafeERC20, Ownable, Pausable  

---

## 🧾 Structs
```solidity
struct WorkOrder {
    uint256 id;
    uint256 grossYield;
    uint256 tokenizedValue;
    uint256 reserveAmount;
    bool repaid;
    string description;
}
