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

