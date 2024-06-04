# MockHook
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/mocks/MockHook.sol)

**Inherits:**
[IModule](/contracts/interfaces/modules/IModule.sol/interface.IModule.md)


## Functions
### onInstall


```solidity
function onInstall(bytes calldata) external override;
```

### onUninstall


```solidity
function onUninstall(bytes calldata) external override;
```

### preCheck


```solidity
function preCheck(address, uint256, bytes calldata) external returns (bytes memory);
```

### postCheck


```solidity
function postCheck(bytes calldata hookData) external;
```

### isModuleType


```solidity
function isModuleType(uint256 moduleTypeId) external pure returns (bool);
```

### isInitialized


```solidity
function isInitialized(address) external pure returns (bool);
```

## Events
### PreCheckCalled

```solidity
event PreCheckCalled();
```

### PostCheckCalled

```solidity
event PostCheckCalled();
```

