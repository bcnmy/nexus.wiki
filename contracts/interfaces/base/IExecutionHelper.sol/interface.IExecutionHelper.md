# IExecutionHelper
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/base/IExecutionHelper.sol)

**Inherits:**
[IExecutionHelperEventsAndErrors](/contracts/interfaces/base/IExecutionHelperEventsAndErrors.sol/interface.IExecutionHelperEventsAndErrors.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for executing transactions on behalf of smart accounts within the Nexus system.

*Extends functionality for transaction execution with error handling as defined in IExecutionHelperEventsAndErrors.*


## Functions
### execute

Executes a transaction with specified execution mode and calldata.

*This function ensures that the execution complies with smart account execution policies and handles errors appropriately.*


```solidity
function execute(ExecutionMode mode, bytes calldata executionCalldata) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mode`|`ExecutionMode`|The execution mode, defining how the transaction is processed.|
|`executionCalldata`|`bytes`|The calldata to execute.|


### executeFromExecutor

Allows an executor module to perform transactions on behalf of the account.


```solidity
function executeFromExecutor(ExecutionMode mode, bytes calldata executionCalldata) external payable returns (bytes[] memory returnData);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mode`|`ExecutionMode`|The execution mode that details how the transaction should be handled.|
|`executionCalldata`|`bytes`|The transaction data to be executed.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`returnData`|`bytes[]`|The result of the execution, allowing for error handling and results interpretation by the executor module.|


