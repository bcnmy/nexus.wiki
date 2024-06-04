# MockExecutor
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/mocks/MockExecutor.sol)

**Inherits:**
[IExecutor](/contracts/interfaces/modules/IExecutor.sol/interface.IExecutor.md)


## Functions
### onInstall


```solidity
function onInstall(bytes calldata data) external override;
```

### onUninstall


```solidity
function onUninstall(bytes calldata data) external override;
```

### executeViaAccount


```solidity
function executeViaAccount(INexus account, address target, uint256 value, bytes calldata callData) external returns (bytes[] memory returnData);
```

### executeBatchViaAccount


```solidity
function executeBatchViaAccount(INexus account, Execution[] calldata execs) external returns (bytes[] memory returnData);
```

### tryExecuteViaAccount


```solidity
function tryExecuteViaAccount(INexus account, address target, uint256 value, bytes calldata callData) external returns (bytes[] memory returnData);
```

### tryExecuteBatchViaAccount


```solidity
function tryExecuteBatchViaAccount(INexus account, Execution[] calldata execs) external returns (bytes[] memory returnData);
```

### customExecuteViaAccount


```solidity
function customExecuteViaAccount(
    ExecutionMode mode,
    INexus account,
    address target,
    uint256 value,
    bytes calldata callData
)
    external
    returns (bytes[] memory returnData);
```

### isModuleType


```solidity
function isModuleType(uint256 moduleTypeId) external pure returns (bool);
```

### getModuleTypes


```solidity
function getModuleTypes() external view returns (EncodedModuleTypes);
```

### isInitialized


```solidity
function isInitialized(address) external pure override returns (bool);
```

