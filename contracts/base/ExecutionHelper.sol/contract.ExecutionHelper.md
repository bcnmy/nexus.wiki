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


# ModuleManager

## Functions
### onlyExecutorModule

Ensures the message sender is a registered executor module.


```solidity
modifier onlyExecutorModule() virtual;
```

### withHook

Does pre-checks and post-checks using an installed hook on the account.

*sender, msg.data and msg.value is passed to the hook to implement custom flows.*


```solidity
modifier withHook();
```

### fallback

*Fallback function to manage incoming calls using designated handlers based on the call type.*


```solidity
fallback() external payable override(Receiver) receiverFallback;
```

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


