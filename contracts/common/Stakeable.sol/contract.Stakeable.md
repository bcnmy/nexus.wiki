# Stakeable
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/common/Stakeable.sol)

**Inherits:**
Ownable, [IStakeable](/contracts/interfaces/common/IStakeable.sol/interface.IStakeable.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Provides functionality to stake, unlock, and withdraw Ether on an EntryPoint.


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

