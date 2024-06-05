# ExecutionHelper
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/base/ExecutionHelper.sol)

**Inherits:**
[IExecutionHelperEventsAndErrors](/contracts/interfaces/base/IExecutionHelperEventsAndErrors.sol/interface.IExecutionHelperEventsAndErrors.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Implements execution management within the Nexus suite, facilitating transaction execution strategies and
error handling.

*Provides mechanisms for direct and batched transactions with both committed and tentative execution strategies
as per ERC-4337 and ERC-7579 standards.*


## Functions
### _execute

Executes a call to a target address with specified value and data.


```solidity
function _execute(address target, uint256 value, bytes calldata callData) internal virtual returns (bytes memory result);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`target`|`address`|The address to execute the call on.|
|`value`|`uint256`|The amount of wei to send with the call.|
|`callData`|`bytes`|The calldata to send.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`result`|`bytes`|The bytes returned from the execution.|


### _tryExecute

Tries to execute a call and captures if it was successful or not.

*Similar to _execute but returns a success boolean and catches reverts instead of propagating them.*


```solidity
function _tryExecute(address target, uint256 value, bytes calldata callData) internal virtual returns (bool success, bytes memory result);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`target`|`address`|The address to execute the call on.|
|`value`|`uint256`|The amount of wei to send with the call.|
|`callData`|`bytes`|The calldata to send.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`success`|`bool`|True if the execution was successful, false otherwise.|
|`result`|`bytes`|The bytes returned from the execution.|


### _executeBatch

Executes a batch of calls.


```solidity
function _executeBatch(Execution[] calldata executions) internal returns (bytes[] memory result);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executions`|`Execution[]`|An array of Execution structs each containing target, value, and calldata.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`result`|`bytes[]`|An array of results from each executed call.|


### _tryExecuteBatch

Tries to execute a batch of calls and emits an event for each unsuccessful call.


```solidity
function _tryExecuteBatch(Execution[] calldata executions) internal returns (bytes[] memory result);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executions`|`Execution[]`|An array of Execution structs.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`result`|`bytes[]`|An array of results, with unsuccessful calls marked by events.|


