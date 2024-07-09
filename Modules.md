Nexus is following the [ERC-7579](https://eips.ethereum.org/EIPS/eip-7579#modules) specification. ERC-7579 is the standard for minimal _modular_ smart accounts.
Thus, modules are crucial component that allows to add features and extend the functionality of Nexus.

There are currently 4 module types specified in ERC-7579 and all of them are supported by Nexus:
- Validators: validate userOperations as per [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337).
- Executors: can initiate executions on behalf of the Smart Account they are installed on. 
- Fallback handlers: extend the native functionality of the Smart Account. Calls to functions which are not implemented in the Smart Account are forwarded to fallbacks handlers.
- Hooks: hook executions by executing code before and after execution.

## Installation
### Install module
Nexus implements ERC-7579 `installModule` interface for the installation of the modules.
It allows specifying which module to install and accepts data to perform the initial configuration for a module being installed.
Another important parameter that has to be provided at module installation is the `moduleTypeId`.

### Module Type Id
It is an incremental identifier, which must be used by accounts, modules and other entities to identify the module type.
Validator modules have type id: 1
Executors have type id: 2
Fallback Handlers have type id: 3
and Hooks have type id: 4
Every module self-reports its type via `isModuleType(uint256 moduleTypeId)` method.
Module can implements several types, i.e. be a validator and an executor at the same time.

### Module enable mode
There is another way to install the module.
Sometimes, there can be a situation, when user wants to use the modules, which is not enabled yet. In this case we'd want to avoid sending a separate userOperation that installs the module. If the module we want to install before the usage is executor, this can be simply solved by batching `installModule(executor)` call before the call that goes through this executor. However, that would not work for validators, as validation phase in 4337 goes before execution, thus the new validator should be enabled _before_ it is used for the validation.
Enable Mode allows to enable the module in the beginning of the validation phase. To achieve this, user signs the data object that describes which module is going to be installed and how it should be configured during the installation.
Any module type can be installed via Module Enable Mode, however we believe it makes most sense for validators and hooks.

## Usage of Modules

## Querying installed modules

## Uninstalling the module
