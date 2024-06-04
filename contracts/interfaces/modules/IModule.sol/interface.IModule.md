# IModule
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/modules/IModule.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for module management in smart accounts, complying with ERC-7579 specifications.

*Defines the lifecycle hooks and checks for modules within the smart account architecture.
This interface includes methods for installing, uninstalling, and verifying module types and initialization status.*


## Functions
### onInstall

Installs the module with necessary initialization data.

*Reverts if the module is already initialized.*


```solidity
function onInstall(bytes calldata data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`data`|`bytes`|Arbitrary data required for initializing the module during `onInstall`.|


### onUninstall

Uninstalls the module and allows for cleanup via arbitrary data.

*Reverts if any issues occur that prevent clean uninstallation.*


```solidity
function onUninstall(bytes calldata data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`data`|`bytes`|Arbitrary data required for deinitializing the module during `onUninstall`.|


### isModuleType

Determines if the module matches a specific module type.

*Should return true if the module corresponds to the type ID, false otherwise.*


```solidity
function isModuleType(uint256 moduleTypeId) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|Numeric ID of the module type as per ERC-7579 specifications.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module is of the specified type, false otherwise.|


### isInitialized

Checks if the module has been initialized for a specific smart account.

*Returns true if initialized, false otherwise.*


```solidity
function isInitialized(address smartAccount) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`smartAccount`|`address`|Address of the smart account to check for initialization status.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module is initialized for the given smart account, false otherwise.|


