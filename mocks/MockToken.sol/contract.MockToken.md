# MockToken
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/mocks/MockToken.sol)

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

