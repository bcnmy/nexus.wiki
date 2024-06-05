# IERC4337Account
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/IERC4337Account.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

This interface defines the necessary validation and execution methods for smart accounts under the ERC-4337 standard.

*Provides a structure for implementing custom validation logic and execution methods that comply with ERC-4337 "account abstraction" specs.
The validation method ensures proper signature and nonce verification before proceeding with transaction execution, critical for securing userOps.
Also allows for the optional definition of an execution method to handle transactions post-validation, enhancing flexibility.*


## Functions
### validateUserOp

Validate user's signature and nonce
the entryPoint will make the call to the recipient only if this validation call returns successfully.
signature failure should be reported by returning SIG_VALIDATION_FAILED (1).
This allows making a "simulation call" without a valid signature
Other failures (e.g. nonce mismatch, or invalid signature format) should still revert to signal failure.

*ERC-4337-v-0.7 validation stage*

*Must validate caller is the entryPoint.
Must validate the signature and nonce*


```solidity
function validateUserOp(
    PackedUserOperation calldata userOp,
    bytes32 userOpHash,
    uint256 missingAccountFunds
)
    external
    returns (uint256 validationData);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|             - The user operation that is about to be executed.|
|`userOpHash`|`bytes32`|         - Hash of the user's request data. can be used as the basis for signature.|
|`missingAccountFunds`|`uint256`|- Missing funds on the account's deposit in the entrypoint. This is the minimum amount to transfer to the sender(entryPoint) to be able to make the call. The excess is left as a deposit in the entrypoint for future calls. Can be withdrawn anytime using "entryPoint.withdrawTo()". In case there is a paymaster in the request (or the current deposit is high enough), this value will be zero.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`validationData`|`uint256`|      - Packaged ValidationData structure. use `_packValidationData` and `_unpackValidationData` to encode and decode. <20-byte> sigAuthorizer - 0 for valid signature, 1 to mark signature failure, otherwise, an address of an "authorizer" contract. <6-byte> validUntil - Last timestamp this operation is valid. 0 for "indefinite" <6-byte> validAfter - First timestamp this operation is valid If an account doesn't use time-range, it is enough to return SIG_VALIDATION_FAILED value (1) for signature failure. Note that the validation code cannot use block.timestamp (or block.number) directly.|


### executeUserOp

Account may implement this execute method.
passing this methodSig at the beginning of callData will cause the entryPoint to pass the
full UserOp (and hash)
to the account.
The account should skip the methodSig, and use the callData (and optionally, other UserOp
fields)

*ERC-4337-v-0.7 optional execution path*


```solidity
function executeUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|             - The operation that was just validated.|
|`userOpHash`|`bytes32`|         - Hash of the user's request data.|


