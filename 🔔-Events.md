event MintProposed(uint256 proposalId, uint256 grossYield, string description);
event MintExecuted(uint256 workOrderId, uint256 tokenizedValue);
event TokensPurchased(address indexed buyer, uint256 usdcAmount, uint256 tokensMinted);
event WorkOrderPaid(uint256 workOrderId, uint256 amount);
event Redeemed(address indexed user, uint256 tokenAmount, uint256 usdcReturned);
event FeeChangeProposed(uint256 newFee);
event FeeChangeExecuted(uint256 newFee);
