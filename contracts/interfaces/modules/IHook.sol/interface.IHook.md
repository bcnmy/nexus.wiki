# IHook
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/modules/IHook.sol)

**Inherits:**
[IModule](/contracts/interfaces/modules/IModule.sol/interface.IModule.md)

Provides methods for pre-checks and post-checks of transactions to ensure conditions and state consistency.

*Defines two critical lifecycle hooks in the transaction process: `preCheck` and `postCheck`.
These methods facilitate validating conditions prior to execution and verifying state changes afterwards, respectively.*


## Functions
### preCheck

Performs checks before a transaction is executed, potentially modifying the transaction context.

*This method is called before the execution of a transaction to validate and possibly adjust execution context.*


```solidity
function preCheck(address msgSender, uint256 msgValue, bytes calldata msgData) external returns (bytes memory hookData);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`msgSender`|`address`|The original sender of the transaction.|
|`msgValue`|`uint256`|The amount of wei sent with the call.|
|`msgData`|`bytes`|The calldata of the transaction.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`hookData`|`bytes`|Data that may be used or modified throughout the transaction lifecycle, passed to `postCheck`.|


### postCheck

Performs checks after a transaction is executed to ensure state consistency and log results.

*This method is called after the execution of a transaction to verify and react to the execution outcome.*


```solidity
function postCheck(bytes calldata hookData) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hookData`|`bytes`|Data returned from `preCheck`, containing execution context or modifications.|


