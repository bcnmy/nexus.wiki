# K1Validator

**Inherits:**
[IValidator](/contracts/interfaces/modules/IValidator.sol/interface.IValidator.md)

Validates user operation signatures for smart accounts.


## State Variables
### smartAccountOwners
Mapping of smart account addresses to their respective owner addresses


```solidity
mapping(address => address) public smartAccountOwners;
```


## Functions
### onInstall

Called upon module installation to set the owner of the smart account


```solidity
function onInstall(bytes calldata data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`data`|`bytes`|Encoded address of the owner|


### onUninstall

Called upon module uninstallation to remove the owner of the smart account


```solidity
function onUninstall(bytes calldata) external;
```

### isInitialized

Checks if the smart account is initialized with an owner


```solidity
function isInitialized(address smartAccount) external view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`smartAccount`|`address`|The address of the smart account|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the smart account has an owner, false otherwise|


### validateUserOp

Validates a user operation by checking the signature against the owner's address


```solidity
function validateUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`userOp`|`PackedUserOperation`|The user operation to validate|
|`userOpHash`|`bytes32`|The hash of the user operation|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The validation result (0 for success, 1 for failure)|


### isValidSignatureWithSender

Validates a signature with the sender's address


```solidity
function isValidSignatureWithSender(address, bytes32 hash, bytes calldata data) external view returns (bytes4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||
|`hash`|`bytes32`|The hash of the data to validate|
|`data`|`bytes`|The signature data|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bytes4`|The magic value if the signature is valid, otherwise an invalid value|


### name

Returns the name of the module


```solidity
function name() external pure returns (string memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`string`|The name of the module|


### version

Returns the version of the module


```solidity
function version() external pure returns (string memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`string`|The version of the module|


### isModuleType

Checks if the module is of the specified type


```solidity
function isModuleType(uint256 typeID) external pure returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`typeID`|`uint256`|The type ID to check|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the module is of the specified type, false otherwise|


## Errors
### NoOwnerProvided
Error to indicate that no owner was provided during installation


```solidity
error NoOwnerProvided();
```

