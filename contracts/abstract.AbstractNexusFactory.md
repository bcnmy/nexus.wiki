# Nexus Smart Account Documentation

## Table of Contents

- [Nexus Smart Account Documentation](#nexus-smart-account-documentation)
  - [Table of Contents](#table-of-contents)
- [AbstractNexusFactory](#abstractnexusfactory)
  - [State Variables](#state-variables)
    - [ACCOUNT\_IMPLEMENTATION](#account_implementation)
  - [Functions](#functions)
    - [constructor](#constructor)
    - [createAccount](#createaccount)
    - [computeAccountAddress](#computeaccountaddress)
- [BiconomyMetaFactory](#biconomymetafactory)
  - [State Variables](#state-variables-1)
    - [factoryWhitelist](#factorywhitelist)
  - [Functions](#functions-1)
    - [constructor](#constructor-1)
    - [addFactoryToWhitelist](#addfactorytowhitelist)
    - [removeFactoryFromWhitelist](#removefactoryfromwhitelist)
    - [deployWithFactory](#deploywithfactory)
    - [isFactoryWhitelisted](#isfactorywhitelisted)
  - [Errors](#errors)
    - [FactoryNotWhitelisted](#factorynotwhitelisted)
    - [InvalidFactoryAddress](#invalidfactoryaddress)
    - [ZeroAddressNotAllowed](#zeroaddressnotallowed)
    - [CallToDeployWithFactoryFailed](#calltodeploywithfactoryfailed)
- [K1ValidatorFactory](#k1validatorfactory)
  - [State Variables](#state-variables-2)
    - [ACCOUNT\_IMPLEMENTATION](#account_implementation-1)
    - [K1\_VALIDATOR](#k1_validator)
    - [BOOTSTRAPPER](#bootstrapper)
  - [Functions](#functions-2)
    - [constructor](#constructor-2)
    - [createAccount](#createaccount-1)
    - [computeAccountAddress](#computeaccountaddress-1)
  - [Events](#events)
    - [AccountCreated](#accountcreated)
  - [Errors](#errors-1)
    - [ZeroAddressNotAllowed](#zeroaddressnotallowed-1)
- [ModuleWhitelistFactory](#modulewhitelistfactory)
  - [State Variables](#state-variables-3)
    - [moduleWhitelist](#modulewhitelist)
  - [Functions](#functions-3)
    - [constructor](#constructor-3)
    - [addModuleToWhitelist](#addmoduletowhitelist)
    - [removeModuleFromWhitelist](#removemodulefromwhitelist)
    - [createAccount](#createaccount-2)
    - [computeAccountAddress](#computeaccountaddress-2)
    - [isModuleWhitelisted](#ismodulewhitelisted)
  - [Errors](#errors-2)
    - [ModuleNotWhitelisted](#modulenotwhitelisted)
    - [ZeroAddressNotAllowed](#zeroaddressnotallowed-2)
- [NexusAccountFactory](#nexusaccountfactory)
  - [Functions](#functions-4)
    - [constructor](#constructor-4)
    - [createAccount](#createaccount-3)
    - [computeAccountAddress](#computeaccountaddress-3)

---

# AbstractNexusFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/factory/AbstractNexusFactory.sol)

**Inherits:**
[Stakeable](/contracts/common/Stakeable.sol/contract.Stakeable.md), [IAbstractNexusFactory](/contracts/interfaces/factory/IAbstractNexusFactory.sol/interface.IAbstractNexusFactory.md)

Provides common functionality for Nexus factories, enabling the creation and management of Modular Smart Accounts.

## State Variables
### ACCOUNT_IMPLEMENTATION
Address of the implementation contract used to create new Nexus instances.

*This address is immutable and set upon deployment, ensuring the implementation cannot be changed.*

```solidity
address public immutable ACCOUNT_IMPLEMENTATION;
```

> [!IMPORTANT]
> **ACCOUNT_IMPLEMENTATION:** This address is immutable and set upon deployment, ensuring the implementation cannot be changed. This ensures the security and integrity of the deployed Nexus accounts.

## Functions
### constructor
Constructor to set the smart account implementation address and the factory owner.

```solidity
constructor(address implementation_, address owner_) Stakeable(owner_);
```
**Parameters**

| Name             | Type     | Description                                              |
|------------------|----------|----------------------------------------------------------|
| `implementation_`| `address`| The address of the Nexus implementation to be used for all deployments. |
| `owner_`         | `address`| The address of the owner of the factory.                 |

### createAccount
Creates a new Nexus with the provided initialization data.

```solidity
function createAccount(bytes calldata initData, bytes32 salt) external payable virtual override returns (address payable);
```
**Parameters**

| Name        | Type     | Description                                              |
|-------------|----------|----------------------------------------------------------|
| `initData`  | `bytes`  | Initialization data to be called on the new Smart Account. |
| `salt`      | `bytes32`| Unique salt for the Smart Account creation.              |

**Returns**

| Name        | Type            | Description                                   |
|-------------|-----------------|-----------------------------------------------|
| `<none>`    | `address payable`| The address of the newly created Nexus.       |

> [!CAUTION]
> **createAccount:** Ensure the initData and salt are correctly specified to avoid deploying multiple accounts at the same address or creating unintended behavior.

### computeAccountAddress
Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.

```solidity
function computeAccountAddress(bytes calldata initData, bytes32 salt) external view virtual override returns (address payable expectedAddress);
```
**Parameters**

| Name        | Type     | Description                                              |
|-------------|----------|----------------------------------------------------------|
| `initData`  | `bytes`  | Initialization data to be called on the new Smart Account. |
| `salt`      | `bytes32`| Unique salt for the Smart Account creation.              |

**Returns**

| Name           | Type            | Description                                                     |
|----------------|-----------------|-----------------------------------------------------------------|
| `expectedAddress`| `address payable`| The expected address at which the Nexus contract will be deployed if the provided parameters are used. |

---

# BiconomyMetaFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/factory/BiconomyMetaFactory.sol)

**Inherits:**
[Stakeable](/contracts/common/Stakeable.sol/contract.Stakeable.md)

Manages the creation of Modular Smart Accounts compliant with ERC-7579 and ERC-4337 using a factory pattern.

*Utilizes the `Stakeable` for staking requirements. This contract serves as a 'Meta' factory to generate new Nexus instances using specific chosen and approved factories.*

*Can whitelist factories, deploy accounts with chosen factory and required data for that factory. The factories could possibly enshrine specific modules to avoid arbitrary execution and prevent griefing.*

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

| Name        | Type     | Description               |
|-------------|----------|---------------------------|
| `owner_`    | `address`| The address of the owner. |

### addFactoryToWhitelist
Adds an address to the factory whitelist.

```solidity
function addFactoryToWhitelist(address factory) external onlyOwner;
```
**Parameters**

| Name       | Type     | Description              |
|------------|----------|--------------------------|
| `factory`  | `address`| The address to be whitelisted. |

> [!IMPORTANT]
> **addFactoryToWhitelist:** Only add trusted factories to the whitelist to ensure security and prevent unauthorized deployments.

### removeFactoryFromWhitelist
Removes an address from the factory whitelist.

```solidity
function removeFactoryFromWhitelist(address factory) external onlyOwner;
```
**Parameters**

| Name       | Type     | Description              |
|------------|----------|--------------------------|
| `factory`  | `address`| The address to be removed from the whitelist. |

> [!WARNING]
> **removeFactoryFromWhitelist:** Removing a factory from the whitelist can disrupt existing processes. Ensure this action is intentional and necessary.

### deployWithFactory
Deploys a new Nexus with a specific factory and initialization data.

*Uses factory.call(factoryData) to post the encoded data for the method to be called on the Factory. These factories could enshrine specific modules to avoid arbitrary execution and prevent griefing. Another benefit of this pattern is that the factory can be upgraded without changing this contract.*

```solidity
function deployWithFactory(address factory, bytes calldata factoryData) external payable returns (address payable createdAccount);
```
**Parameters**

| Name          | Type     | Description                                        |
|---------------|----------|----------------------------------------------------|
| `factory`     | `address`| The address of the factory to be used for deployment. |
| `factoryData` | `bytes`  | The encoded data for the method to be called on the Factory. |

**Returns**

| Name            | Type            | Description                                 |
|-----------------|-----------------|---------------------------------------------|
| `createdAccount`| `address payable`| The address of the newly created Nexus account. |

> [!IMPORTANT]
> **deployWithFactory:** Uses the factory pattern to deploy new Nexus accounts. Ensuring that only whitelisted factories are used is crucial to prevent unauthorized deployments.

### isFactoryWhitelisted
Checks if an address is whitelisted.

```solidity
function isFactoryWhitelisted(address factory) public view returns (bool);
```
**Parameters**

| Name       | Type     | Description               |
|------------|----------|---------------------------|
| `factory`  | `address`| The address to check.     |

**Returns**

| Name        | Type   | Description                        |
|-------------|--------|------------------------------------|
| `<none>`    | `bool` | True if the factory is whitelisted, false otherwise. |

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

---

# K1ValidatorFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/factory/K1ValidatorFactory.sol)

**Inherits:**
[Stakeable](/contracts/common/Stakeable.sol/contract.Stakeable.md)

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

| Name           | Type        | Description                                                |
|----------------|-------------|------------------------------------------------------------|
| `implementation`| `address`  | The address of the Nexus implementation to be used for all deployments. |
| `factoryOwner` | `address`   | The address of the factory owner.                           |
| `k1Validator`  | `address`   | The address of the K1 Validator module to be used for all deployments. |
| `bootstrapper` | `Bootstrap` | The address of the Bootstrapper module to be used for all deployments. |

### createAccount
Creates a new Nexus with a specific validator and initialization data.

```solidity
function createAccount(address eoaOwner, uint256 index) external payable returns (address payable);
```
**Parameters**

| Name        | Type     | Description                                            |
|-------------|----------|--------------------------------------------------------|
| `eoaOwner`  | `address`| The address of the EOA owner of the Nexus.             |
| `index`     | `uint256`| The index of the Nexus.                                |

**Returns**

| Name        | Type            | Description                                   |
|-------------|-----------------|-----------------------------------------------|
| `<none>`    | `address payable`| The address of the newly created Nexus.       |

> [!CAUTION]
> **createAccount:** This function sets up a new Nexus with a specific validator. Ensure the eoaOwner and index are correctly provided to avoid misconfiguration.

### computeAccountAddress
Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.

```solidity
function computeAccountAddress(address, uint256) external view returns (address payable expectedAddress);
```
**Parameters**

| Name        | Type     | Description             |
|-------------|----------|-------------------------|
| `<none>`    | `address`|                         |
| `<none>`    | `uint256`|                         |

**Returns**

| Name           | Type            | Description                                                     |
|----------------|-----------------|-----------------------------------------------------------------|
| `expectedAddress`| `address payable`| The expected address at which the Nexus contract will be deployed if the provided parameters are used. |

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

---

# ModuleWhitelistFactory
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/factory/ModuleWhitelistFactory.sol)

**Inherits:**
[AbstractNexusFactory](/contracts/factory/AbstractNexusFactory.sol/abstract.AbstractNexusFactory.md)

Factory for creating Nexus accounts with whitelisted modules. Ensures compliance with ERC-7579 and ERC-4337 standards.

## State Variables
### moduleWhitelist
Mapping to store the addresses of whitelisted modules.

```solidity
mapping(address => bool) public moduleWhitelist;
```

## Functions
### constructor
Constructor to set the smart account implementation address and owner.

```solidity
constructor(address implementation_, address owner_) AbstractNexusFactory(implementation_, owner_);
```
**Parameters**

| Name             | Type     | Description                                              |
|------------------|----------|----------------------------------------------------------|
| `implementation_`| `address`| The address of the Nexus implementation to be used for all deployments. |
| `owner_`         | `address`| The address of the owner of the factory.                 |

### addModuleToWhitelist
Adds an address to the module whitelist.

```solidity
function addModuleToWhitelist(address module) external onlyOwner;
```
**Parameters**

| Name       | Type     | Description              |
|------------|----------|--------------------------|
| `module`   | `address`| The address to be whitelisted. |

> [!IMPORTANT]
> **addModuleToWhitelist:** Only add trusted modules to the whitelist to ensure security and prevent unauthorized deployments.

### removeModuleFromWhitelist
Removes an address from the module whitelist.

```solidity
function removeModuleFromWhitelist(address module) external onlyOwner;
```
**Parameters**

| Name       | Type     | Description              |
|------------|----------|--------------------------|
| `module`   | `address`| The address to be removed from the whitelist. |

> [!WARNING]
> **removeModuleFromWhitelist:** Removing a module from the whitelist can disrupt existing processes. Ensure this action is intentional and necessary.

### createAccount
Creates a new Nexus account with the provided initialization data.

```solidity
function createAccount(bytes calldata initData, bytes32 salt) external payable override returns (address payable);
```
**Parameters**

| Name        | Type     | Description                                              |
|-------------|----------|----------------------------------------------------------|
| `initData`  | `bytes`  | Initialization data to be called on the new Smart Account. |
| `salt`      | `bytes32`| Unique salt for the Smart Account creation.              |

**Returns**

| Name        | Type            | Description                                   |
|-------------|-----------------|-----------------------------------------------|
| `<none>`    | `address payable`| The address of the newly created Nexus.       |

> [!CAUTION]
> **createAccount:** This function handles the creation of new Nexus accounts. Make sure the initData and salt are properly validated to ensure the correct deployment of accounts.

### computeAccountAddress
Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.

```solidity
function computeAccountAddress(bytes calldata, bytes32) external view override returns (address payable expectedAddress);
```
**Parameters**

| Name        | Type     | Description          |
|-------------|----------|----------------------|
| `<none>`    | `bytes`  |                      |
| `<none>`    | `bytes32`|                      |

**Returns**

| Name           | Type            | Description                                                     |
|----------------|-----------------|-----------------------------------------------------------------|
| `expectedAddress`| `address payable`| The expected address at which the Nexus contract will be deployed if the provided parameters are used. |

### isModuleWhitelisted
Checks if a module is whitelisted.

```solidity
function isModuleWhitelisted(address module) public view returns (bool);
```
**Parameters**

| Name       | Type     | Description               |
|------------|----------|---------------------------|
| `module`   | `address`| The address of the module to check. |

**Returns**

| Name        | Type   | Description                        |
|-------------|--------|------------------------------------|
| `<none>`    | `bool` | True if the module is whitelisted, false otherwise. |

## Errors
### ModuleNotWhitelisted
Error thrown when a non-whitelisted module is used.

```solidity
error ModuleNotWhitelisted(address module);
```

**Parameters**

| Name     | Type     | Description                      |
|----------|----------|----------------------------------|
| `module` | `address`| The module address that is not whitelisted. |

### ZeroAddressNotAllowed
Error thrown when a zero address is provided.

```solidity
error ZeroAddressNotAllowed();
```

---

# NexusAccountFactory

**Inherits:**
[AbstractNexusFactory](/contracts/factory/AbstractNexusFactory.sol/abstract.AbstractNexusFactory.md)

Manages the creation of Modular Smart Accounts compliant with ERC-7579 and ERC-4337 using a factory pattern.

## Functions
### constructor
Constructor to set the smart account implementation address and owner.

```solidity
constructor(address implementation_, address owner_) AbstractNexusFactory(implementation_, owner_);
```
**Parameters**

| Name             | Type     | Description                                              |
|------------------|----------|----------------------------------------------------------|
| `implementation_`| `address`| The address of the Nexus implementation to be used for all deployments. |
| `owner_`         | `address`| The address of the owner of the factory.                 |

### createAccount
Creates a new Nexus account with the provided initialization data.

```solidity
function createAccount(bytes calldata initData, bytes32 salt) external payable override returns (address payable);
```
**Parameters**

| Name        | Type     | Description                                              |
|-------------|----------|----------------------------------------------------------|
| `initData`  | `bytes`  | Initialization data to be called on the new Smart Account. |
| `salt`      | `bytes32`| Unique salt for the Smart Account creation.              |

**Returns**

| Name        | Type            | Description                                   |
|-------------|-----------------|-----------------------------------------------|
| `<none>`    | `address payable`| The address of the newly created Nexus account. |

> [!CAUTION]
> **createAccount:** This function handles the creation of new Nexus accounts. Make sure the initData and salt are properly validated to ensure the correct deployment of accounts.

### computeAccountAddress
Computes the expected address of a Nexus contract using the factory's deterministic deployment algorithm.

```solidity
function computeAccountAddress(bytes calldata, bytes32) external view override returns (address payable expectedAddress);
```
**Parameters**

| Name        | Type     | Description          |
|-------------|----------|----------------------|
| `<none>`    | `bytes`  |                      |
| `<none>`    | `bytes32`|                      |

**Returns**

| Name           | Type            | Description                                                     |
|----------------|-----------------|-----------------------------------------------------------------|
| `expectedAddress`| `address payable`| The expected address at which the Nexus contract will be deployed if the provided parameters are used. |

---