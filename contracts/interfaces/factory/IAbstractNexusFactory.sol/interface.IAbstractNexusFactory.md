# IAbstractNexusFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/factory/IAbstractNexusFactory.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface that provides the essential structure for Nexus factories.


## Functions
### createAccount

Creates a new Nexus with initialization data.


```solidity
function createAccount(bytes calldata initData, bytes32 salt) external payable returns (address payable);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`initData`|`bytes`|Initialization data to be called on the new Smart Account.|
|`salt`|`bytes32`|Unique salt for the Smart Account creation.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`address payable`|The address of the newly created Nexus.|


### computeAccountAddress

Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.


```solidity
function computeAccountAddress(bytes calldata initData, bytes32 salt) external view returns (address payable expectedAddress);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`initData`|`bytes`|Initialization data to be called on the new Smart Account.|
|`salt`|`bytes32`|Unique salt for the Smart Account creation.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`expectedAddress`|`address payable`|The expected address at which the Nexus contract will be deployed if the provided parameters are used.|


## Events
### AccountCreated
Emitted when a new Smart Account is created.


```solidity
event AccountCreated(address indexed account, bytes indexed initData, bytes32 indexed salt);
```

## Errors
### ImplementationAddressCanNotBeZero
Error thrown when the implementation address is zero.


```solidity
error ImplementationAddressCanNotBeZero();
```

