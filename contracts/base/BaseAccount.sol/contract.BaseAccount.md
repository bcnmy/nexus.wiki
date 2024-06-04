# BaseAccount
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/base/BaseAccount.sol)

**Inherits:**
[IBaseAccount](/contracts/interfaces/base/IBaseAccount.sol/interface.IBaseAccount.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Implements ERC-4337 and ERC-7579 standards for account management and access control within the Nexus suite.

*Manages entry points and configurations as specified in the ERC-4337 and ERC-7579 documentation.*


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

### addDeposit

Adds deposit to the EntryPoint to fund transactions.


```solidity
function addDeposit() external payable virtual;
```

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


