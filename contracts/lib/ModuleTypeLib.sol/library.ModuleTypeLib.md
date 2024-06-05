# ModuleTypeLib
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/lib/ModuleTypeLib.sol)

A library for handling module types and encoding them as bits


## Functions
### isType

Checks if the given EncodedModuleTypes contains a specific module type


```solidity
function isType(EncodedModuleTypes self, ModuleType moduleTypeId) internal pure returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`self`|`EncodedModuleTypes`|The encoded module types|
|`moduleTypeId`|`ModuleType`|The module type to check for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module type is present, false otherwise|


### bitEncode

Encodes an array of ModuleType into a single EncodedModuleTypes bitmask


```solidity
function bitEncode(ModuleType[] memory moduleTypes) internal pure returns (EncodedModuleTypes);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypes`|`ModuleType[]`|An array of ModuleType to encode|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`EncodedModuleTypes`|The encoded module types|


### bitEncodeCalldata

Encodes a calldata array of ModuleType into a single EncodedModuleTypes bitmask


```solidity
function bitEncodeCalldata(ModuleType[] calldata moduleTypes) internal pure returns (EncodedModuleTypes);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypes`|`ModuleType[]`|A calldata array of ModuleType to encode|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`EncodedModuleTypes`|The encoded module types|


