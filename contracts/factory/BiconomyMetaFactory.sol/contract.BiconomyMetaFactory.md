# BiconomyMetaFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/factory/BiconomyMetaFactory.sol)

**Inherits:**
[Stakeable](/contracts/common/Stakeable.sol/contract.Stakeable.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Manages the creation of Modular Smart Accounts compliant with ERC-7579 and ERC-4337 using a factory pattern.

*Utilizes the `Stakeable` for staking requirements.
This contract serves as a 'Meta' factory to generate new Nexus instances using specific chosen and approved factories.*

*Can whitelist factories, deploy accounts with chosen factory and required data for that factory.
The factories could possibly enshrine specific modules to avoid arbitrary execution and prevent griefing.*


## State Variables
### factoryWhitelist
Stores the factory addresses that are whitelisted.


```solidity
mapping(address => bool) public factoryWhitelist;
```


## Functions
### constructor

Constructor to set the owner of the contract.


```solidity
constructor(address owner_) Stakeable(owner_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`owner_`|`address`|The address of the owner.|


### addFactoryToWhitelist

Adds an address to the factory whitelist.


```solidity
function addFactoryToWhitelist(address factory) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`factory`|`address`|The address to be whitelisted.|


### removeFactoryFromWhitelist

Removes an address from the factory whitelist.


```solidity
function removeFactoryFromWhitelist(address factory) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`factory`|`address`|The address to be removed from the whitelist.|


### deployWithFactory

Deploys a new Nexus with a specific factory and initialization data.

*Uses factory.call(factoryData) to post the encoded data for the method to be called on the Factory.
These factories could enshrine specific modules to avoid arbitrary execution and prevent griefing.
Another benefit of this pattern is that the factory can be upgraded without changing this contract.*


```solidity
function deployWithFactory(address factory, bytes calldata factoryData) external payable returns (address payable createdAccount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`factory`|`address`|The address of the factory to be used for deployment.|
|`factoryData`|`bytes`|The encoded data for the method to be called on the Factory.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`createdAccount`|`address payable`|The address of the newly created Nexus account.|


### isFactoryWhitelisted

Checks if an address is whitelisted.


```solidity
function isFactoryWhitelisted(address factory) public view returns (bool);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`factory`|`address`|The address to check.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`bool`|True if the factory is whitelisted, false otherwise.|


## Errors
### FactoryNotWhitelisted
Error thrown when the factory is not whitelisted.


```solidity
error FactoryNotWhitelisted();
```

### InvalidFactoryAddress
Error thrown when the factory address is zero.


```solidity
error InvalidFactoryAddress();
```

### ZeroAddressNotAllowed
Error thrown when the owner address is zero.


```solidity
error ZeroAddressNotAllowed();
```

### CallToDeployWithFactoryFailed
Error thrown when the call to deploy with factory failed.


```solidity
error CallToDeployWithFactoryFailed();
```

