# MockInvalidModule
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/mocks/MockInvalidModule.sol)

**Inherits:**
[IModule](/contracts/interfaces/modules/IModule.sol/interface.IModule.md)


## Functions
### onInstall


```solidity
function onInstall(bytes calldata data) external pure;
```

### onUninstall


```solidity
function onUninstall(bytes calldata data) external pure;
```

### isModuleType


```solidity
function isModuleType(uint256 moduleTypeId) external pure returns (bool);
```

### isInitialized


```solidity
function isInitialized(address) external pure returns (bool);
```

