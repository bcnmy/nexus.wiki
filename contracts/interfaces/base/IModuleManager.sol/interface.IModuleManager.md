# IModuleManager
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/base/IModuleManager.sol)

**Inherits:**
[IModuleManagerEventsAndErrors](/contracts/interfaces/base/IModuleManagerEventsAndErrors.sol/interface.IModuleManagerEventsAndErrors.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for managing modules within Smart Accounts, providing methods for installation and removal of modules.

*Extends the IModuleManagerEventsAndErrors interface to include event and error definitions.*


## Functions
### installModule

Installs a Module of a specific type onto the smart account.


```solidity
function installModule(uint256 moduleTypeId, address module, bytes calldata initData) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The identifier for the module type.|
|`module`|`address`|The address of the module to be installed.|
|`initData`|`bytes`|Initialization data for configuring the module upon installation.|


### uninstallModule

Uninstalls a Module of a specific type from the smart account.


```solidity
function uninstallModule(uint256 moduleTypeId, address module, bytes calldata deInitData) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The identifier for the module type being uninstalled.|
|`module`|`address`|The address of the module to uninstall.|
|`deInitData`|`bytes`|De-initialization data for configuring the module upon uninstallation.|


### isModuleInstalled

Checks if a specific module is installed on the smart account.


```solidity
function isModuleInstalled(uint256 moduleTypeId, address module, bytes calldata additionalContext) external view returns (bool installed);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The module type identifier to check.|
|`module`|`address`|The address of the module.|
|`additionalContext`|`bytes`|Additional information that may be required to verify the module's installation.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`installed`|`bool`|True if the module is installed, false otherwise.|


