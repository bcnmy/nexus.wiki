# IModuleManagerEventsAndErrors
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/base/IModuleManagerEventsAndErrors.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Provides event and error definitions for actions related to module management in smart accounts.

*Used by IModuleManager to define the events and errors associated with the installation and management of modules.*


## Events
### ModuleInstalled
Emitted when a module is installed onto a smart account.


```solidity
event ModuleInstalled(uint256 moduleTypeId, address module);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The identifier for the type of module installed.|
|`module`|`address`|The address of the installed module.|

### ModuleUninstalled
Emitted when a module is uninstalled from a smart account.


```solidity
event ModuleUninstalled(uint256 moduleTypeId, address module);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The identifier for the type of module uninstalled.|
|`module`|`address`|The address of the uninstalled module.|

## Errors
### CannotRemoveLastValidator
*Thrown when an attempt is made to uninstall the last validator module, which is prohibited.*


```solidity
error CannotRemoveLastValidator();
```

### InvalidModule
*Thrown when the specified module address is not recognized as valid.*


```solidity
error InvalidModule(address module);
```

### InvalidModuleTypeId
*Thrown when an invalid module type identifier is provided.*


```solidity
error InvalidModuleTypeId(uint256 moduleTypeId);
```

### ModuleAlreadyInstalled
*Thrown when there is an attempt to install a module that is already installed.*


```solidity
error ModuleAlreadyInstalled(uint256 moduleTypeId, address module);
```

### UnauthorizedOperation
*Thrown when an operation is performed by an unauthorized operator.*


```solidity
error UnauthorizedOperation(address operator);
```

### ModuleNotInstalled
*Thrown when there is an attempt to uninstall a module that is not installed.*


```solidity
error ModuleNotInstalled(uint256 moduleTypeId, address module);
```

### ModuleAddressCanNotBeZero
*Thrown when a module address is set to zero.*


```solidity
error ModuleAddressCanNotBeZero();
```

### HookPostCheckFailed
*Thrown when a post-check fails after hook execution.*


```solidity
error HookPostCheckFailed();
```

### HookAlreadyInstalled
*Thrown when there is an attempt to install a hook while another is already installed.*


```solidity
error HookAlreadyInstalled(address currentHook);
```

### FallbackAlreadyInstalledForSelector
*Thrown when there is an attempt to install a fallback handler for a selector already having one.*


```solidity
error FallbackAlreadyInstalledForSelector(bytes4 selector);
```

### FallbackNotInstalledForSelector
*Thrown when there is an attempt to uninstall a fallback handler for a selector that does not have one installed.*


```solidity
error FallbackNotInstalledForSelector(bytes4 selector);
```

### FallbackHandlerUninstallFailed
*Thrown when a fallback handler fails to uninstall properly.*


```solidity
error FallbackHandlerUninstallFailed();
```

### MissingFallbackHandler
*Thrown when no fallback handler is available for a given selector.*


```solidity
error MissingFallbackHandler(bytes4 selector);
```

### FallbackSelectorForbidden
*Thrown when there is an attempt to install a forbidden selector as a fallback handler.*


```solidity
error FallbackSelectorForbidden();
```

