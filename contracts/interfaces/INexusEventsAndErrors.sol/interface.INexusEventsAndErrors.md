# INexusEventsAndErrors
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/INexusEventsAndErrors.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Defines common errors for the Nexus smart account management interface.


## Events
### Executed
Emitted when a user operation is executed from `executeUserOp`


```solidity
event Executed(PackedUserOperation userOp, bytes innerCallRet);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|The user operation that was executed.|
|`innerCallRet`|`bytes`|The return data from the inner call execution.|

## Errors
### UnsupportedModuleType
Error thrown when an unsupported ModuleType is requested.


```solidity
error UnsupportedModuleType(uint256 moduleTypeId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The ID of the unsupported module type.|

### UnsupportedCallType
Error thrown when an execution with an unsupported CallType was made.


```solidity
error UnsupportedCallType(CallType callType);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`callType`|`CallType`|The unsupported call type.|

### UnsupportedExecType
Error thrown when an execution with an unsupported ExecType was made.


```solidity
error UnsupportedExecType(ExecType execType);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`execType`|`ExecType`|The unsupported execution type.|

### ExecutionFailed
Error thrown on failed execution.


```solidity
error ExecutionFailed();
```

### MismatchModuleTypeId
Error thrown when there is a mismatch between the provided module type ID and the actual module type.


```solidity
error MismatchModuleTypeId(uint256 moduleTypeId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The mismatched module type ID.|

### NexusInitializationFailed
Error thrown when the Factory fails to initialize the account with posted bootstrap data.


```solidity
error NexusInitializationFailed();
```

### EntryPointCanNotBeZero
Error thrown when a zero address is provided as the Entry Point address.


```solidity
error EntryPointCanNotBeZero();
```

### InvalidImplementationAddress
Error thrown when the provided implementation address is invalid.


```solidity
error InvalidImplementationAddress();
```

### ImplementationIsNotAContract
Error thrown when the provided implementation address is not a contract.


```solidity
error ImplementationIsNotAContract();
```

### InnerCallFailed
Error thrown when an inner call fails.


```solidity
error InnerCallFailed();
```

