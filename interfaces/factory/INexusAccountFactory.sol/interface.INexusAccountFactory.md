# INexusAccountFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/factory/INexusAccountFactory.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for creating Smart Accounts within the Nexus suite, compliant with ERC-4337 and ERC-7579.

*This interface defines the creation method for Smart Accounts, specifying the necessary parameters for account setup and configuration.
It includes an event that logs the creation of new accounts, detailing the associated modules and their installation data.
This contract supports dynamic account creation using modular designs for varied validation strategies and operational scopes.*


## Functions
### createAccount

Creates a new Smart Account with a specified validation module and initialization data.

*Deploys a new Smart Account deterministically using EIP-1167 minimal proxy pattern and initializes it with the provided module and data.*


```solidity
function createAccount(bytes calldata initData, bytes32 salt) external payable returns (address payable account);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`initData`|`bytes`|initialization data to be called on the new Smart Account.|
|`salt`|`bytes32`|unique salt for the Smart Account creation. enables multiple SA deployment for the same initData (modules, ownership info etc).|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address payable`|The address of the newly created payable Smart Account.|


## Events
### AccountCreated
Emitted when a new Smart Account is created, capturing the account details and associated module configurations.


```solidity
event AccountCreated(address indexed account, bytes indexed initData, bytes32 indexed salt);
```

## Errors
### ImplementationAddressCanNotBeZero
*Thrown when the implementation address is zero address.*


```solidity
error ImplementationAddressCanNotBeZero();
```

