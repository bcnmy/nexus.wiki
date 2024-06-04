# MockValidator
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/mocks/MockValidator.sol)

**Inherits:**
[IValidator](/contracts/interfaces/modules/IValidator.sol/interface.IValidator.md)


## State Variables
### smartAccountOwners

```solidity
mapping(address => address) public smartAccountOwners;
```


## Functions
### validateUserOp


```solidity
function validateUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash) external view returns (uint256 validation);
```

### isValidSignatureWithSender


```solidity
function isValidSignatureWithSender(address, bytes32 hash, bytes calldata signature) external view returns (bytes4);
```

### onInstall


```solidity
function onInstall(bytes calldata data) external;
```

### onUninstall


```solidity
function onUninstall(bytes calldata data) external;
```

### isModuleType


```solidity
function isModuleType(uint256 moduleTypeId) external pure returns (bool);
```

### isOwner


```solidity
function isOwner(address account, address owner) external view returns (bool);
```

### isInitialized


```solidity
function isInitialized(address) external pure returns (bool);
```

### getOwner


```solidity
function getOwner(address account) external view returns (address);
```

