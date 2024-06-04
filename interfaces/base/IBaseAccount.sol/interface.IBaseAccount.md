# IBaseAccount
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/base/IBaseAccount.sol)

**Inherits:**
[IBaseAccountEventsAndErrors](/contracts/interfaces/base/IBaseAccountEventsAndErrors.sol/interface.IBaseAccountEventsAndErrors.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for the BaseAccount functionalities compliant with ERC-7579 and ERC-4337.

*Interface for organizing the base functionalities using the Nexus suite.*


## Functions
### addDeposit

Adds deposit to the EntryPoint to fund transactions.


```solidity
function addDeposit() external payable;
```

### withdrawDepositTo

Withdraws ETH from the EntryPoint to a specified address.


```solidity
function withdrawDepositTo(address to, uint256 amount) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`to`|`address`|The address to receive the withdrawn funds.|
|`amount`|`uint256`|The amount to withdraw.|


### nonce

Gets the nonce for a particular key.


```solidity
function nonce(uint192 key) external view returns (uint256);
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
function getDeposit() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current balance held at the EntryPoint.|


### entryPoint

Retrieves the address of the EntryPoint contract, currently using version 0.7.


```solidity
function entryPoint() external view returns (address);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`|The address of the EntryPoint contract.|


