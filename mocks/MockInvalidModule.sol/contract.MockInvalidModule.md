# MockInvalidModule
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/mocks/MockInvalidModule.sol)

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

