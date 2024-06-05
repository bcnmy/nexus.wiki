
# Table of Contents

- [Table of Contents](#table-of-contents)
- [Nexus](#nexus)
  - [State Variables](#state-variables)
  - [State Variables](#state-variables-1)
    - [\_MESSAGE\_TYPEHASH](#_message_typehash)
    - [\_SELF](#_self)
    - [\_PERSONAL\_SIGN\_TYPEHASH](#_personal_sign_typehash)
  - [Functions](#functions)
    - [constructor](#constructor)
    - [validateUserOp](#validateuserop)
    - [execute](#execute)
    - [executeFromExecutor](#executefromexecutor)
    - [executeUserOp](#executeuserop)
    - [installModule](#installmodule)
    - [uninstallModule](#uninstallmodule)
    - [initializeAccount](#initializeaccount)
    - [isValidSignature](#isvalidsignature)
    - [getImplementation](#getimplementation)
    - [supportsModule](#supportsmodule)
    - [supportsExecutionMode](#supportsexecutionmode)
    - [isModuleInstalled](#ismoduleinstalled)
    - [hashTypedData](#hashtypeddata)
    - [DOMAIN\_SEPARATOR](#domain_separator)
    - [accountId](#accountid)
    - [upgradeToAndCall](#upgradetoandcall)
    - [replaySafeHash](#replaysafehash)
    - [\_authorizeUpgrade](#_authorizeupgrade)
    - [\_eip712Hash](#_eip712hash)
    - [\_erc1271HashForIsValidSignatureViaNestedEIP712](#_erc1271hashforisvalidsignaturevianestedeip712)
    - [\_domainNameAndVersion](#_domainnameandversion)
    - [\_handleSingleExecution](#_handlesingleexecution)
    - [\_handleBatchExecution](#_handlebatchexecution)
    - [\_isModuleInstalled](#_ismoduleinstalled)
    - [\_typedDataSignFields](#_typeddatasignfields)
- [BaseAccount](#baseaccount)
  - [State Variables](#state-variables-2)
    - [\_ACCOUNT\_IMPLEMENTATION\_ID](#_account_implementation_id)
    - [\_ENTRYPOINT](#_entrypoint)
  - [Functions](#functions-1)
    - [onlyEntryPointOrSelf](#onlyentrypointorself)
    - [onlyEntryPoint](#onlyentrypoint)
    - [payPrefund](#payprefund)
    - [addDeposit](#adddeposit)
    - [withdrawDepositTo](#withdrawdepositto)
    - [nonce](#nonce)
    - [getDeposit](#getdeposit)
    - [entryPoint](#entrypoint)
- [ExecutionHelper](#executionhelper)
  - [Functions](#functions-2)
    - [\_execute](#_execute)
    - [\_tryExecute](#_tryexecute)
    - [\_executeBatch](#_executebatch)
    - [\_tryExecuteBatch](#_tryexecutebatch)
- [ModuleManager](#modulemanager)
  - [Functions](#functions-3)
    - [onlyExecutorModule](#onlyexecutormodule)
    - [withHook](#withhook)
    - [fallback](#fallback)
    - [getValidatorsPaginated](#getvalidatorspaginated)
    - [getExecutorsPaginated](#getexecutorspaginated)
    - [getActiveHook](#getactivehook)
    - [getFallbackHandlerBySelector](#getfallbackhandlerbyselector)
    - [\_initModuleManager](#_initmodulemanager)
    - [\_installValidator](#_installvalidator)
    - [\_uninstallValidator](#_uninstallvalidator)
    - [\_installExecutor](#_installexecutor)
    - [\_uninstallExecutor](#_uninstallexecutor)
    - [\_installHook](#_installhook)
    - [\_uninstallHook](#_uninstallhook)
    - [\_setHook](#_sethook)
    - [\_installFallbackHandler](#_installfallbackhandler)
    - [\_uninstallFallbackHandler](#_uninstallfallbackhandler)
    - [\_isFallbackHandlerInstalled](#_isfallbackhandlerinstalled)
    - [\_isFallbackHandlerInstalled](#_isfallbackhandlerinstalled-1)
    - [\_isValidatorInstalled](#_isvalidatorinstalled)
    - [\_isExecutorInstalled](#_isexecutorinstalled)
    - [\_isHookInstalled](#_ishookinstalled)
    - [\_getHook](#_gethook)
    - [\_paginate](#_paginate)
- [Storage](#storage)
  - [State Variables](#state-variables-3)
    - [\_STORAGE\_LOCATION](#_storage_location)
  - [Functions](#functions-4)
    - [\_getAccountStorage](#_getaccountstorage)
- [Stakeable](#stakeable)
  - [Functions](#functions-5)
    - [constructor](#constructor-1)
    - [addStake](#addstake)
    - [unlockStake](#unlockstake)
    - [withdrawStake](#withdrawstake)
  - [Errors](#errors)
    - [InvalidEntryPointAddress](#invalidentrypointaddress)



# Nexus

## State Variables
- [_MESSAGE_TYPEHASH](#_MESSAGE_TYPEHASH)
- [_SELF](#_SELF)
- [_PERSONAL_SIGN_TYPEHASH](#_PERSONAL_SIGN_TYPEHASH)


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

> [!IMPORTANT]  
> **validateUserOp:** This function validates user operations, ensuring that signatures and nonces are correct. Incorrect handling can lead to unauthorized transactions. Make sure to verify all parameters and handle funds appropriately.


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


> [!IMPORTANT]  
> **execute:** Executes transactions in single or batch modes. Ensure that the execution mode and calldata are correctly specified to prevent unintended behavior. This function is protected by multiple modifiers for security.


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

> [!CAUTION]  
> **executeFromExecutor:** This function allows executor modules to execute transactions. It is essential to ensure that only authorized executor modules can call this function to maintain security.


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

> [!IMPORTANT]  
> **installModule:** Installs a new module to the smart account. Ensure that the module type and initialization data are correct to prevent system misconfiguration.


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


> [!CAUTION]  
> **uninstallModule:** Uninstalls a module from the smart account. Handle the operation carefully to ensure that essential modules are not removed, which could disrupt account functionality.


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

> [!WARNING]  
> **upgradeToAndCall:** Upgrades the contract to a new implementation. Ensure that the new implementation is secure and thoroughly tested to avoid introducing vulnerabilities.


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


> [!IMPORTANT]  
> **_authorizeUpgrade:** Ensures that only authorized callers can upgrade the smart contract implementation. This is crucial for maintaining control over contract upgrades and preventing unauthorized changes.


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



# BaseAccount

## State Variables
### _ACCOUNT_IMPLEMENTATION_ID
Identifier for this implementation on the network


```solidity
string internal constant _ACCOUNT_IMPLEMENTATION_ID = "biconomy.nexus.1.0.0-beta";
```


### _ENTRYPOINT
The canonical address for the ERC4337 EntryPoint contract, version 0.7.
This address is consistent across all supported networks.


```solidity
address internal immutable _ENTRYPOINT;
```


## Functions
### onlyEntryPointOrSelf

*Ensures the caller is either the EntryPoint or this account itself.
Reverts with AccountAccessUnauthorized if the check fails.*


```solidity
modifier onlyEntryPointOrSelf();
```

### onlyEntryPoint

*Ensures the caller is the EntryPoint.
Reverts with AccountAccessUnauthorized if the check fails.*


```solidity
modifier onlyEntryPoint();
```

### payPrefund

*Sends to the EntryPoint (i.e. `msg.sender`) the missing funds for this transaction.
Subclass MAY override this modifier for better funds management.
(e.g. send to the EntryPoint more than the minimum required, so that in future transactions
it will not be required to send again)
`missingAccountFunds` is the minimum value this modifier should send the EntryPoint,
which MAY be zero, in case there is enough deposit, or the userOp has a paymaster.*


```solidity
modifier payPrefund(uint256 missingAccountFunds) virtual;
```

> [!IMPORTANT]  
> **payPrefund:** This modifier ensures that the EntryPoint receives the necessary transaction funds. Handle funds properly to avoid transaction failures.


### addDeposit

Adds deposit to the EntryPoint to fund transactions.


```solidity
function addDeposit() external payable virtual;
```

> [!CAUTION]  
> **withdrawDepositTo:** This function involves transferring funds. Ensure that the correct address and amount are specified to prevent any loss of funds.


### withdrawDepositTo

Withdraws ETH from the EntryPoint to a specified address.


```solidity
function withdrawDepositTo(address to, uint256 amount) external payable virtual onlyEntryPointOrSelf;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address to receive the withdrawn funds.|
|`amount`|`uint256`|The amount to withdraw.|


### nonce

Gets the nonce for a particular key.


```solidity
function nonce(uint192 key) external view virtual returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`key`|`uint192`|The nonce key.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The nonce associated with the key.|


### getDeposit

Returns the current deposit balance of this account on the EntryPoint.


```solidity
function getDeposit() external view virtual returns (uint256 result);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`result`|`uint256`|The current balance held at the EntryPoint.|


### entryPoint

Retrieves the address of the EntryPoint contract, currently using version 0.7.

*This function returns the address of the canonical ERC4337 EntryPoint contract.
It can be overridden to return a different EntryPoint address if needed.*


```solidity
function entryPoint() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the EntryPoint contract.|


# ExecutionHelper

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

> [!IMPORTANT]  
> **_execute:** Executes a call to a target address. It is crucial to ensure that the target, value, and calldata are correctly specified to avoid errors.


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

> [!CAUTION]  
> **_tryExecute:** This function attempts to execute a call and catches reverts instead of propagating them. Use it to handle failed transactions gracefully.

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


# ModuleManager

## Functions
### onlyExecutorModule

Ensures the message sender is a registered executor module.


```solidity
modifier onlyExecutorModule() virtual;
```

> [!IMPORTANT]  
> **onlyExecutorModule:** Ensures that only registered executor modules can call the function. This enhances module security and prevents unauthorized access.


### withHook

Does pre-checks and post-checks using an installed hook on the account.

*sender, msg.data and msg.value is passed to the hook to implement custom flows.*


```solidity
modifier withHook();
```

> [!CAUTION]  
> **withHook:** This modifier executes pre-checks and post-checks using installed hooks. Ensure that the hooks are correctly implemented to avoid unexpected behaviors.


### fallback

*Fallback function to manage incoming calls using designated handlers based on the call type.*


```solidity
fallback() external payable override(Receiver) receiverFallback;
```

> [!IMPORTANT]  
> **fallback:** This function manages incoming calls using designated handlers. Properly define handlers to manage unexpected calls effectively.


### getValidatorsPaginated

*Retrieves a paginated list of validator addresses from the linked list.
This utility function is not defined by the ERC-7579 standard and is implemented to facilitate
easier management and retrieval of large sets of validator modules.*


```solidity
function getValidatorsPaginated(address cursor, uint256 size) external view returns (address[] memory array, address next);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`cursor`|`address`|The address to start pagination from, or zero to start from the first entry.|
|`size`|`uint256`|The number of validator addresses to return.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`array`|`address[]`|An array of validator addresses.|
|`next`|`address`|The address to use as a cursor for the next page of results.|


### getExecutorsPaginated

*Retrieves a paginated list of executor addresses from the linked list.
This utility function is not defined by the ERC-7579 standard and is implemented to facilitate
easier management and retrieval of large sets of executor modules.*


```solidity
function getExecutorsPaginated(address cursor, uint256 size) external view returns (address[] memory array, address next);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`cursor`|`address`|The address to start pagination from, or zero to start from the first entry.|
|`size`|`uint256`|The number of executor addresses to return.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`array`|`address[]`|An array of executor addresses.|
|`next`|`address`|The address to use as a cursor for the next page of results.|


### getActiveHook

Retrieves the currently active hook address.


```solidity
function getActiveHook() external view returns (address hook);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The address of the active hook module.|


### getFallbackHandlerBySelector

Fetches the fallback handler for a specific selector.


```solidity
function getFallbackHandlerBySelector(bytes4 selector) external view returns (CallType, address);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`selector`|`bytes4`|The function selector to query.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`CallType`|calltype The type of call that the handler manages.|
|`<none>`|`address`|handler The address of the fallback handler.|


### _initModuleManager

*Initializes the module manager by setting up default states for validators and executors.*


```solidity
function _initModuleManager() internal virtual;
```

### _installValidator

*Installs a new validator module after checking if it matches the required module type.*


```solidity
function _installValidator(address validator, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validator`|`address`|The address of the validator module to be installed.|
|`data`|`bytes`|Initialization data to configure the validator upon installation.|


### _uninstallValidator

*Uninstalls a validator module /!\ ensuring the account retains at least one validator.*


```solidity
function _uninstallValidator(address validator, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validator`|`address`|The address of the validator to be uninstalled.|
|`data`|`bytes`|De-initialization data to configure the validator upon uninstallation.|

> [!CAUTION]  
> **_uninstallValidator:** This function ensures the account retains at least one validator. Be cautious when uninstalling to maintain account functionality.


### _installExecutor

*Installs a new executor module after checking if it matches the required module type.*


```solidity
function _installExecutor(address executor, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executor`|`address`|The address of the executor module to be installed.|
|`data`|`bytes`|Initialization data to configure the executor upon installation.|


> [!IMPORTANT]  
> **_installExecutor:** Installs a new executor module. Ensure that the executor meets required specifications to avoid issues.


### _uninstallExecutor

*Uninstalls an executor module by removing it from the executors list.*


```solidity
function _uninstallExecutor(address executor, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executor`|`address`|The address of the executor to be uninstalled.|
|`data`|`bytes`|De-initialization data to configure the executor upon uninstallation.|


> [!CAUTION]  
> **_uninstallExecutor:** Uninstalls an executor module. Handle the removal process correctly to maintain account integrity.


### _installHook

*Installs a hook module, ensuring no other hooks are installed before proceeding.*


```solidity
function _installHook(address hook, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The address of the hook to be installed.|
|`data`|`bytes`|Initialization data to configure the hook upon installation.|

> [!IMPORTANT]  
> **_installHook:** Installs a hook module. Ensure no other hooks are installed to avoid conflicts.


### _uninstallHook

*Uninstalls a hook module, ensuring the current hook matches the one intended for uninstallation.*


```solidity
function _uninstallHook(address hook, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The address of the hook to be uninstalled.|
|`data`|`bytes`|De-initialization data to configure the hook upon uninstallation.|

> [!CAUTION]  
> **_uninstallHook:** Uninstalls a hook module. Verify that the current hook matches the intended one to avoid errors.

### _setHook

*Sets the current hook in the storage to the specified address.*


```solidity
function _setHook(address hook) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The new hook address.|


### _installFallbackHandler

*Installs a fallback handler for a given selector with initialization data.*


```solidity
function _installFallbackHandler(address handler, bytes calldata params) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`handler`|`address`|The address of the fallback handler to install.|
|`params`|`bytes`|The initialization parameters including the selector and call type.|


### _uninstallFallbackHandler

*Uninstalls a fallback handler for a given selector.*


```solidity
function _uninstallFallbackHandler(address fallbackHandler, bytes calldata data) internal virtual;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`fallbackHandler`|`address`|The address of the fallback handler to uninstall.|
|`data`|`bytes`|The de-initialization data containing the selector.|


### _isFallbackHandlerInstalled

*Checks if a fallback handler is set for a given selector.*


```solidity
function _isFallbackHandlerInstalled(bytes4 selector) internal view virtual returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`selector`|`bytes4`|The function selector to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if a fallback handler is set, otherwise false.|


### _isFallbackHandlerInstalled

*Checks if the expected fallback handler is installed for a given selector.*


```solidity
function _isFallbackHandlerInstalled(bytes4 selector, address expectedHandler) internal view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`selector`|`bytes4`|The function selector to check.|
|`expectedHandler`|`address`|The address of the handler expected to be installed.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the installed handler matches the expected handler, otherwise false.|


### _isValidatorInstalled

*Checks if a validator is currently installed.*


```solidity
function _isValidatorInstalled(address validator) internal view virtual returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validator`|`address`|The address of the validator to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the validator is installed, otherwise false.|


### _isExecutorInstalled

*Checks if an executor is currently installed.*


```solidity
function _isExecutorInstalled(address executor) internal view virtual returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`executor`|`address`|The address of the executor to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the executor is installed, otherwise false.|


### _isHookInstalled

*Checks if a hook is currently installed.*


```solidity
function _isHookInstalled(address hook) internal view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The address of the hook to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the hook is installed, otherwise false.|


### _getHook

*Retrieves the current hook from the storage.*


```solidity
function _getHook() internal view returns (address hook);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`hook`|`address`|The address of the current hook.|


### _paginate

*Helper function to paginate entries in a SentinelList.*


```solidity
function _paginate(
    SentinelListLib.SentinelList storage list,
    address cursor,
    uint256 size
)
    private
    view
    returns (address[] memory array, address nextCursor);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`list`|`SentinelListLib.SentinelList`|The SentinelList to paginate.|
|`cursor`|`address`|The cursor to start paginating from.|
|`size`|`uint256`|The number of entries to return.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`array`|`address[]`|The array of addresses in the list.|
|`nextCursor`|`address`|The cursor for the next page of entries.|


# Storage

## State Variables
### _STORAGE_LOCATION

```solidity
bytes32 private constant _STORAGE_LOCATION = 0x00000000000000000000000000000006e7cbd8cb82505941fba30d1eb5b82f00;
```


## Functions
### _getAccountStorage

*Utilizes ERC-7201's namespaced storage pattern for isolated storage access. This method computes
the storage slot based on a predetermined location, ensuring collision-resistant storage for contract states.*


```solidity
function _getAccountStorage() internal pure returns (AccountStorage storage $);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`$`|`AccountStorage`|The proxy to the `AccountStorage` struct, providing a reference to the namespaced storage slot.|

> [!IMPORTANT]  
> **_getAccountStorage:** Utilizes ERC-7201's namespaced storage pattern for isolated storage access. This method ensures collision-resistant storage for contract states.



# Stakeable

## Functions
### constructor


```solidity
constructor(address newOwner);
```

### addStake

Stakes a certain amount of Ether on an EntryPoint.

*The contract should have enough Ether to cover the stake.*


```solidity
function addStake(address epAddress, uint32 unstakeDelaySec) external payable onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`epAddress`|`address`|The address of the EntryPoint where the stake is added.|
|`unstakeDelaySec`|`uint32`|The delay in seconds before the stake can be unlocked.|


### unlockStake

Unlocks the stake on an EntryPoint.

*This starts the unstaking delay after which funds can be withdrawn.*


```solidity
function unlockStake(address epAddress) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`epAddress`|`address`|The address of the EntryPoint from which the stake is to be unlocked.|


### withdrawStake

Withdraws the stake from an EntryPoint to a specified address.

*This can only be done after the unstaking delay has passed since the unlock.*


```solidity
function withdrawStake(address epAddress, address payable withdrawAddress) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`epAddress`|`address`|The address of the EntryPoint where the stake is withdrawn from.|
|`withdrawAddress`|`address payable`|The address to receive the withdrawn stake.|


## Errors
### InvalidEntryPointAddress
Error thrown when an invalid EntryPoint address is provided.


```solidity
error InvalidEntryPointAddress();
```

