# MockHandler
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/mocks/MockHandler.sol)

**Inherits:**
[IFallback](/contracts/interfaces/modules/IFallback.sol/interface.IFallback.md)


## State Variables
### count

```solidity
uint256 public count;
```


### NAME

```solidity
string public constant NAME = "Default Handler";
```


### VERSION

```solidity
string public constant VERSION = "1.0.0";
```


## Functions
### fallback


```solidity
fallback() external;
```

### onGenericFallback


```solidity
function onGenericFallback(address sender, uint256 value, bytes calldata data) external returns (bytes4);
```

### onInstall


```solidity
function onInstall(bytes calldata data) external override;
```

### onUninstall


```solidity
function onUninstall(bytes calldata data) external override;
```

### isModuleType


```solidity
function isModuleType(uint256 moduleTypeId) external pure override returns (bool);
```

### isInitialized


```solidity
function isInitialized(address) external pure override returns (bool);
```

### stateChangingFunction


```solidity
function stateChangingFunction() external;
```

### successFunction


```solidity
function successFunction() external pure returns (bytes32);
```

### revertingFunction


```solidity
function revertingFunction() external pure;
```

### getState


```solidity
function getState() external view returns (uint256);
```

## Events
### GenericFallbackCalled

```solidity
event GenericFallbackCalled(address sender, uint256 value, bytes data);
```

## Errors
### NonExistingMethodCalled

```solidity
error NonExistingMethodCalled(bytes4 selector);
```

