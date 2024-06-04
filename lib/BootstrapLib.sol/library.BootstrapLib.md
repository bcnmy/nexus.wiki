# BootstrapLib
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/lib/BootstrapLib.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Provides utility functions to create and manage BootstrapConfig structures.


## Functions
### createSingleConfig

Creates a single BootstrapConfig structure.


```solidity
function createSingleConfig(address module, bytes memory data) public pure returns (BootstrapConfig memory config);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`module`|`address`|The address of the module.|
|`data`|`bytes`|The initialization data for the module.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`config`|`BootstrapConfig`|A BootstrapConfig structure containing the module and its data.|


### createArrayConfig

Creates an array with a single BootstrapConfig structure.


```solidity
function createArrayConfig(address module, bytes memory data) public pure returns (BootstrapConfig[] memory config);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`module`|`address`|The address of the module.|
|`data`|`bytes`|The initialization data for the module.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`config`|`BootstrapConfig[]`|An array containing a single BootstrapConfig structure.|


### createMultipleConfigs

Creates an array of BootstrapConfig structures.


```solidity
function createMultipleConfigs(address[] memory modules, bytes[] memory datas) public pure returns (BootstrapConfig[] memory configs);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`modules`|`address[]`|An array of module addresses.|
|`datas`|`bytes[]`|An array of initialization data for each module.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`configs`|`BootstrapConfig[]`|An array of BootstrapConfig structures.|


