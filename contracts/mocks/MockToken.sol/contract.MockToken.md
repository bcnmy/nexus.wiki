# MockToken
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/mocks/MockToken.sol)

**Inherits:**
ERC20


## Functions
### constructor


```solidity
constructor(string memory name, string memory symbol) ERC20(name, symbol);
```

### mint


```solidity
function mint(address sender, uint256 amount) external;
```

### decimals


```solidity
function decimals() public view virtual override returns (uint8);
```

