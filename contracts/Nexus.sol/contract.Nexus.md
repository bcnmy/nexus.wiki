# Nexus
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/Nexus.sol)

**Inherits:**
[INexus](/contracts/interfaces/INexus.sol/interface.INexus.md), EIP712, [BaseAccount](/contracts/base/BaseAccount.sol/contract.BaseAccount.md), [ExecutionHelper](/contracts/base/ExecutionHelper.sol/contract.ExecutionHelper.md), [ModuleManager](/contracts/base/ModuleManager.sol/contract.ModuleManager.md), UUPSUpgradeable

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

This contract integrates various functionalities to handle modular smart accounts compliant with ERC-7579 and ERC-4337 standards.

*Comprehensive suite of methods for managing smart accounts, integrating module management, execution management, and upgradability via UUPS.*


## State Variables
### _MESSAGE_TYPEHASH
*Precomputed `typeHash` used to produce EIP-712 compliant hash when applying the anti
cross-account-replay layer.
The original hash must either be:
- An EIP-191 hash: keccak256("\x19Ethereum Signed Message:\n" || len(someMessage) || someMessage)
- An EIP-712 hash: keccak256("\x19\x01" || someDomainSeparator || hashStruct(someStruct))*


```solidity
bytes32 private constant _MESSAGE_TYPEHASH = keccak256("BiconomyNexusMessage(bytes32 hash)");
```


### _SELF

```solidity
address private immutable _SELF;
```


### _PERSONAL_SIGN_TYPEHASH
*`keccak256("PersonalSign(bytes prefixed)")`.*


```solidity
bytes32 internal constant _PERSONAL_SIGN_TYPEHASH = 0x983e65e5148e570cd828ead231ee759a8d7958721a768f93bc4483ba005c32de;
```


## Functions
### constructor

Initializes the smart account with the specified entry point.


```solidity
constructor(address anEntryPoint);
```

### validateUserOp

Validates a user operation against a specified validator, extracted from the operation's nonce.
The entryPoint calls this only if validation succeeds. Fails by returning `VALIDATION_FAILED` for invalid signatures.
Other validation failures (e.g., nonce mismatch) should revert.

*Expects the validator's address to be encoded in the upper 96 bits of the userOp's nonce.
This method forwards the validation task to the extracted validator module address.*


```solidity
function validateUserOp(
    PackedUserOperation calldata userOp,
    bytes32 userOpHash,
    uint256 missingAccountFunds
)
    external
    virtual
    payPrefund(missingAccountFunds)
    onlyEntryPoint
    returns (uint256 validationData);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|The operation to validate, encapsulating all transaction details.|
|`userOpHash`|`bytes32`|Hash of the operation data, used for signature validation.|
|`missingAccountFunds`|`uint256`|Funds missing from the account's deposit necessary for transaction execution. This can be zero if covered by a paymaster or sufficient deposit exists.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`validationData`|`uint256`|Encoded validation result or failure, propagated from the validator module. - Encoded format in validationData: - First 20 bytes: Validator address, 0x0 for valid or specific failure modes. - `SIG_VALIDATION_FAILED` (1) denotes signature validation failure allowing simulation calls without a valid signature.|


### execute

Executes transactions in single or batch modes as specified by the execution mode.

*This function handles transaction execution flexibility and is protected by the `onlyEntryPointOrSelf` modifier.*

*This function also goes through hook checks via withHook modifier.*


```solidity
function execute(ExecutionMode mode, bytes calldata executionCalldata) external payable onlyEntryPointOrSelf withHook;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mode`|`ExecutionMode`|The execution mode detailing how transactions should be handled (single, batch, default, try/catch).|
|`executionCalldata`|`bytes`|The encoded transaction data to execute.|


### executeFromExecutor

Executes transactions from an executor module, supporting both single and batch transactions.

*This function is callable only by an executor module and goes through hook checks.*


```solidity
function executeFromExecutor(
    ExecutionMode mode,
    bytes calldata executionCalldata
)
    external
    payable
    onlyExecutorModule
    withHook
    returns (bytes[] memory returnData);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mode`|`ExecutionMode`|The execution mode (single or batch, default or try).|
|`executionCalldata`|`bytes`|The transaction data to execute.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`returnData`|`bytes[]`|The results of the transaction executions, which may include errors in try mode.|


### executeUserOp

Executes a user operation via a call using the contract's context.

*Only callable by the EntryPoint. Decodes the user operation calldata, skipping the first four bytes, and executes the inner call.*


```solidity
function executeUserOp(PackedUserOperation calldata userOp, bytes32) external payable virtual onlyEntryPoint;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|The user operation to execute, containing transaction details.|
|`<none>`|`bytes32`||


### installModule

Installs a new module to the smart account.

*This function can only be called by the EntryPoint or the account itself for security reasons.*

*This function also goes through hook checks via withHook modifier.*


```solidity
function installModule(uint256 moduleTypeId, address module, bytes calldata initData) external payable onlyEntryPointOrSelf withHook;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The type identifier of the module being installed, which determines its role: - 1 for Validator - 2 for Executor - 3 for Fallback - 4 for Hook|
|`module`|`address`|The address of the module to install.|
|`initData`|`bytes`|Initialization data for the module.|


### uninstallModule

Uninstalls a module from the smart account.

*Ensures that the operation is authorized and valid before proceeding with the uninstallation.*


```solidity
function uninstallModule(uint256 moduleTypeId, address module, bytes calldata deInitData) external payable onlyEntryPointOrSelf;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The type ID of the module to be uninstalled, matching the installation type: - 1 for Validator - 2 for Executor - 3 for Fallback - 4 for Hook|
|`module`|`address`|The address of the module to uninstall.|
|`deInitData`|`bytes`|De-initialization data for the module.|


### initializeAccount


```solidity
function initializeAccount(bytes calldata initData) external payable virtual;
```

### isValidSignature

Validates a signature according to ERC-1271 standards.

*Delegates the validation to a validator module specified within the signature data.*


```solidity
function isValidSignature(bytes32 hash, bytes calldata data) external view virtual override returns (bytes4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hash`|`bytes32`|The hash of the data being validated.|
|`data`|`bytes`|Signature data that needs to be validated.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes4`|The status code of the signature validation (`0x1626ba7e` if valid). bytes4(keccak256("isValidSignature(bytes32,bytes)") = 0x1626ba7e|


### getImplementation

Retrieves the address of the current implementation from the EIP-1967 slot.

Checks the 1967 implementation slot, if not found then checks the slot defined by address (Biconomy V2 smart account)


```solidity
function getImplementation() external view returns (address implementation);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`implementation`|`address`|The address of the current contract implementation.|


### supportsModule

Checks if a specific module type is supported by this smart account.


```solidity
function supportsModule(uint256 moduleTypeId) external view virtual returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The identifier of the module type to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module type is supported, false otherwise.|


### supportsExecutionMode

Determines if a specific execution mode is supported.


```solidity
function supportsExecutionMode(ExecutionMode mode) external view virtual returns (bool isSupported);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`mode`|`ExecutionMode`|The execution mode to evaluate.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`isSupported`|`bool`|True if the execution mode is supported, false otherwise.|


### isModuleInstalled

Determines whether a module is installed on the smart account.


```solidity
function isModuleInstalled(uint256 moduleTypeId, address module, bytes calldata additionalContext) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The ID corresponding to the type of module (Validator, Executor, Fallback, Hook).|
|`module`|`address`|The address of the module to check.|
|`additionalContext`|`bytes`|Optional context that may be needed for certain checks.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module is installed, false otherwise.|


### hashTypedData

*EIP712 hashTypedData method.*


```solidity
function hashTypedData(bytes32 structHash) external view returns (bytes32);
```

### DOMAIN_SEPARATOR

*EIP712 domain separator.*


```solidity
function DOMAIN_SEPARATOR() external view returns (bytes32);
```

### accountId

Returns the account's implementation ID.


```solidity
function accountId() external pure virtual returns (string memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`string`|The unique identifier for this account implementation.|


### upgradeToAndCall

Upgrades the contract to a new implementation and calls a function on the new contract.

Updates two slots 1. ERC1967 slot and
2. address() slot in case if it's potentially upgraded earlier from Biconomy V2 account,
as Biconomy v2 Account (proxy) reads implementation from the slot that is defined by its address


```solidity
function upgradeToAndCall(address newImplementation, bytes calldata data) public payable virtual override onlyEntryPointOrSelf;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newImplementation`|`address`|The address of the new contract implementation.|
|`data`|`bytes`|The calldata to be sent to the new implementation.|


### replaySafeHash

Wrapper around `_eip712Hash()` to produce a replay-safe hash fron the given `hash`.

*The returned EIP-712 compliant replay-safe hash is the result of:
keccak256(
\x19\x01 ||
this.domainSeparator ||
hashStruct(BiconomyNexusMessage({ hash: `hash`}))
)*


```solidity
function replaySafeHash(bytes32 hash) public view virtual returns (bytes32);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hash`|`bytes32`|The original hash.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes32`|The corresponding replay-safe hash.|


### _authorizeUpgrade

*Ensures that only authorized callers can upgrade the smart contract implementation.
This is part of the UUPS (Universal Upgradeable Proxy Standard) pattern.*


```solidity
function _authorizeUpgrade(address newImplementation) internal virtual override(UUPSUpgradeable) onlyEntryPointOrSelf;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`newImplementation`|`address`|The address of the new implementation to upgrade to.|


### _eip712Hash

Returns the EIP-712 typed hash of the `BiconomyNexusMessage(bytes32 hash)` data structure.

*Implements encode(domainSeparator : 𝔹²⁵⁶, message : 𝕊) = "\x19\x01" || domainSeparator ||
hashStruct(message).*

*See https://eips.ethereum.org/EIPS/eip-712#specification.*


```solidity
function _eip712Hash(bytes32 hash) internal view virtual returns (bytes32);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hash`|`bytes32`|The `BiconomyNexusMessage.hash` field to hash.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes32`|The resulting EIP-712 hash.|


### _erc1271HashForIsValidSignatureViaNestedEIP712

*ERC1271 signature validation (Nested EIP-712 workflow).
This implementation uses a nested EIP-712 approach to
prevent signature replays when a single signer owns multiple smart contract accounts,
while still enabling wallet UIs (e.g. Metamask) to show the EIP-712 values.
Crafted for phishing resistance, efficiency, flexibility.
__________________________________________________________________________________________
Glossary:
- `APP_DOMAIN_SEPARATOR`: The domain separator of the `hash`.
Provided by the front end. Intended to be the domain separator of the contract
that will call `isValidSignature` on this account.
- `ACCOUNT_DOMAIN_SEPARATOR`: The domain separator of this account.
See: `EIP712._domainSeparator()`.
__________________________________________________________________________________________
For the `TypedDataSign` workflow, the final hash will be:
```
keccak256(\x19\x01 ‖ APP_DOMAIN_SEPARATOR ‖
hashStruct(TypedDataSign({
contents: hashStruct(originalStruct),
name: keccak256(bytes(eip712Domain().name)),
version: keccak256(bytes(eip712Domain().version)),
chainId: eip712Domain().chainId,
verifyingContract: eip712Domain().verifyingContract,
salt: eip712Domain().salt
extensions: keccak256(abi.encodePacked(eip712Domain().extensions))
}))
)
```
where `‖` denotes the concatenation operator for bytes.
The order of the fields is important: `contents` comes before `name`.
The signature will be `r ‖ s ‖ v ‖
APP_DOMAIN_SEPARATOR ‖ contents ‖ contentsType ‖ uint16(contentsType.length)`,
where `contents` is the bytes32 struct hash of the original struct.
The `APP_DOMAIN_SEPARATOR` and `contents` will be used to verify if `hash` is indeed correct.
__________________________________________________________________________________________
For the `PersonalSign` workflow, the final hash will be:
```
keccak256(\x19\x01 ‖ ACCOUNT_DOMAIN_SEPARATOR ‖
hashStruct(PersonalSign({
prefixed: keccak256(bytes(\x19Ethereum Signed Message:\n ‖
base10(bytes(someString).length) ‖ someString))
}))
)
```
where `‖` denotes the concatenation operator for bytes.
The `PersonalSign` type hash will be `keccak256("PersonalSign(bytes prefixed)")`.
The signature will be `r ‖ s ‖ v`.
__________________________________________________________________________________________
For demo and typescript code, see:
- https://github.com/junomonster/nested-eip-712
- https://github.com/frangio/eip712-wrapper-for-eip1271
Their nomenclature may differ from ours, although the high-level idea is similar.
Of course, if you have control over the codebase of the wallet client(s) too,
you can choose a more minimalistic signature scheme like
`keccak256(abi.encode(address(this), hash))` instead of all these acrobatics.
All these are just for widespread out-of-the-box compatibility with other wallet clients.*


```solidity
function _erc1271HashForIsValidSignatureViaNestedEIP712(
    bytes32 hash,
    bytes calldata signature
)
    internal
    view
    virtual
    returns (bytes32, bytes calldata);
```

### _domainNameAndVersion

*EIP712 domain name and version.*


```solidity
function _domainNameAndVersion() internal pure override returns (string memory name, string memory version);
```

### _handleSingleExecution

*Executes a single transaction based on the specified execution type.*


```solidity
function _handleSingleExecution(bytes calldata executionCalldata, ExecType execType) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executionCalldata`|`bytes`|The calldata containing the transaction details (target address, value, and data).|
|`execType`|`ExecType`|The execution type, which can be DEFAULT (revert on failure) or TRY (return on failure).|


### _handleBatchExecution

*Executes a batch of transactions based on the specified execution type.*


```solidity
function _handleBatchExecution(bytes calldata executionCalldata, ExecType execType) private;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executionCalldata`|`bytes`|The calldata for a batch of transactions.|
|`execType`|`ExecType`|The execution type, which can be DEFAULT (revert on failure) or TRY (return on failure).|


### _isModuleInstalled

Checks if a module is installed on the smart account.


```solidity
function _isModuleInstalled(uint256 moduleTypeId, address module, bytes calldata additionalContext) private view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The module type ID.|
|`module`|`address`|The module address.|
|`additionalContext`|`bytes`|Additional context for checking installation.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module is installed, false otherwise.|


### _typedDataSignFields

*For use in `_erc1271HashForIsValidSignatureViaNestedEIP712`,*


```solidity
function _typedDataSignFields() private view returns (bytes32 m);
```

