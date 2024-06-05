# TokenWithPermit
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/mocks/TokenWithPermit.sol)

**Inherits:**
ERC20Permit


## State Variables
### PERMIT_TYPEHASH_LOCAL

```solidity
bytes32 public constant PERMIT_TYPEHASH_LOCAL = keccak256("Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)");
```


## Functions
### constructor


```solidity
constructor(string memory name, string memory symbol) ERC20Permit(name) ERC20(name, symbol);
```

### mint


```solidity
function mint(address sender, uint256 amount) external;
```

### decimals


```solidity
function decimals() public view virtual override returns (uint8);
```

### permitWith1271


```solidity
function permitWith1271(address owner, address spender, uint256 value, uint256 deadline, bytes calldata signature) public virtual;
```

## Errors
### ERC1271InvalidSigner

```solidity
error ERC1271InvalidSigner(address signer);
```

