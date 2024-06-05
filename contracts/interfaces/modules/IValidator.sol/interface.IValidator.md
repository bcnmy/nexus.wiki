# IValidator
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/modules/IValidator.sol)

**Inherits:**
[IModule](/contracts/interfaces/modules/IModule.sol/interface.IModule.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady


## Functions
### validateUserOp

Validates a user operation as per ERC-4337 standard requirements.

*Should ensure that the signature and nonce are verified correctly before the transaction is allowed to proceed.
The function returns a status code indicating validation success or failure.*


```solidity
function validateUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash) external returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|The user operation containing transaction details to be validated.|
|`userOpHash`|`bytes32`|The hash of the user operation data, used for verifying the signature.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|status The result of the validation process, typically indicating success or the type of failure.|


### isValidSignatureWithSender

Verifies a signature against a hash, using the sender's address as a contextual check.

*Used to confirm the validity of a signature against the specific conditions set by the sender.*


```solidity
function isValidSignatureWithSender(address sender, bytes32 hash, bytes calldata data) external view returns (bytes4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`sender`|`address`|The address from which the operation was initiated, adding an additional layer of validation against the signature.|
|`hash`|`bytes32`|The hash of the data signed.|
|`data`|`bytes`|The signature data to validate.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes4`|magicValue A bytes4 value that corresponds to the ERC-1271 standard, indicating the validity of the signature.|


