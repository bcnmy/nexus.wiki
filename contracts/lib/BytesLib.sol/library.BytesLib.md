# BytesLib
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/lib/BytesLib.sol)

A library for handling bytes data operations


## Functions
### slice

Slices a bytes array from a given start index with a specified length


```solidity
function slice(bytes memory data, uint256 start, uint256 length) internal pure returns (bytes memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`data`|`bytes`|The bytes array to slice|
|`start`|`uint256`|The starting index to slice from|
|`length`|`uint256`|The length of the slice|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes`|The sliced bytes array|


