# K1ValidatorFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/factory/K1ValidatorFactory.sol)

**Inherits:**
[Stakeable](/contracts/common/Stakeable.sol/contract.Stakeable.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Manages the creation of Modular Smart Accounts compliant with ERC-7579 and ERC-4337 using a K1 validator.


## State Variables
### ACCOUNT_IMPLEMENTATION
Stores the implementation contract address used to create new Nexus instances.

*This address is set once upon deployment and cannot be changed afterwards.*


```solidity
address public immutable ACCOUNT_IMPLEMENTATION;
```


### K1_VALIDATOR
Stores the K1 Validator module address.

*This address is set once upon deployment and cannot be changed afterwards.*


```solidity
address public immutable K1_VALIDATOR;
```


### BOOTSTRAPPER
Stores the Bootstrapper module address.

*This address is set once upon deployment and cannot be changed afterwards.*


```solidity
Bootstrap public immutable BOOTSTRAPPER;
```


## Functions
### constructor

Constructor to set the immutable variables.


```solidity
constructor(address implementation, address factoryOwner, address k1Validator, Bootstrap bootstrapper) Stakeable(factoryOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`implementation`|`address`|The address of the Nexus implementation to be used for all deployments.|
|`factoryOwner`|`address`|The address of the factory owner.|
|`k1Validator`|`address`|The address of the K1 Validator module to be used for all deployments.|
|`bootstrapper`|`Bootstrap`|The address of the Bootstrapper module to be used for all deployments.|


### createAccount

Creates a new Nexus with a specific validator and initialization data.


```solidity
function createAccount(address eoaOwner, uint256 index) external payable returns (address payable);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`eoaOwner`|`address`|The address of the EOA owner of the Nexus.|
|`index`|`uint256`|The index of the Nexus.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address payable`|The address of the newly created Nexus.|


### computeAccountAddress

Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.


```solidity
function computeAccountAddress(address, uint256) external view returns (address payable expectedAddress);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address`||
|`<none>`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`expectedAddress`|`address payable`|The expected address at which the Nexus contract will be deployed if the provided parameters are used.|


## Events
### AccountCreated
Emitted when a new Smart Account is created, capturing the account details and associated module configurations.


```solidity
event AccountCreated(address indexed account, address indexed owner, uint256 indexed index);
```

## Errors
### ZeroAddressNotAllowed
Error thrown when a zero address is provided for the implementation, K1 validator, or bootstrapper.


```solidity
error ZeroAddressNotAllowed();
```

