# IAccountConfig
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/base/IAccountConfig.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for querying and verifying configurations of Smart Accounts compliant with ERC-7579.

*Provides methods to check supported execution modes and module types for Smart Accounts, ensuring flexible and extensible configuration.*


## Functions
### accountId

Returns the account ID in a structured format: "vendorname.accountname.semver"


```solidity
function accountId() external view returns (string memory accountImplementationId);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`accountImplementationId`|`string`|The account ID of the smart account|


### supportsExecutionMode

Checks if the account supports a certain execution mode.


```solidity
function supportsExecutionMode(ExecutionMode encodedMode) external view returns (bool supported);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`encodedMode`|`ExecutionMode`|The encoded mode to verify.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`supported`|`bool`|True if the account supports the mode, false otherwise.|


### supportsModule

Checks if the account supports a specific module type.


```solidity
function supportsModule(uint256 moduleTypeId) external view returns (bool supported);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`moduleTypeId`|`uint256`|The module type ID to verify.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`supported`|`bool`|True if the account supports the module type, false otherwise.|


