# Bootstrap
**Inherits:**
[ModuleManager](/contracts/base/ModuleManager.sol/contract.ModuleManager.md)

Manages the installation of modules into Nexus smart accounts using delegatecalls.


## Functions
### initNexusWithSingleValidator

Initializes the Nexus account with a single validator.

*Intended to be called by the Nexus with a delegatecall.*


```solidity
function initNexusWithSingleValidator(IModule validator, bytes calldata data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validator`|`IModule`|The address of the validator module.|
|`data`|`bytes`|The initialization data for the validator module.|


### initNexus

Initializes the Nexus account with multiple modules.

*Intended to be called by the Nexus with a delegatecall.*


```solidity
function initNexus(
    BootstrapConfig[] calldata validators,
    BootstrapConfig[] calldata executors,
    BootstrapConfig calldata hook,
    BootstrapConfig[] calldata fallbacks
)
    external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validators`|`BootstrapConfig[]`|The configuration array for validator modules.|
|`executors`|`BootstrapConfig[]`|The configuration array for executor modules.|
|`hook`|`BootstrapConfig`|The configuration for the hook module.|
|`fallbacks`|`BootstrapConfig[]`|The configuration array for fallback handler modules.|


### initNexusScoped

Initializes the Nexus account with a scoped set of modules.

*Intended to be called by the Nexus with a delegatecall.*


```solidity
function initNexusScoped(BootstrapConfig[] calldata validators, BootstrapConfig calldata hook) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validators`|`BootstrapConfig[]`|The configuration array for validator modules.|
|`hook`|`BootstrapConfig`|The configuration for the hook module.|


### getInitNexusCalldata

Prepares calldata for the initNexus function.


```solidity
function getInitNexusCalldata(
    BootstrapConfig[] calldata validators,
    BootstrapConfig[] calldata executors,
    BootstrapConfig calldata hook,
    BootstrapConfig[] calldata fallbacks
)
    external
    view
    returns (bytes memory init);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validators`|`BootstrapConfig[]`|The configuration array for validator modules.|
|`executors`|`BootstrapConfig[]`|The configuration array for executor modules.|
|`hook`|`BootstrapConfig`|The configuration for the hook module.|
|`fallbacks`|`BootstrapConfig[]`|The configuration array for fallback handler modules.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`init`|`bytes`|The prepared calldata for initNexus.|


### getInitNexusScopedCalldata

Prepares calldata for the initNexusScoped function.


```solidity
function getInitNexusScopedCalldata(BootstrapConfig[] calldata validators, BootstrapConfig calldata hook) external view returns (bytes memory init);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validators`|`BootstrapConfig[]`|The configuration array for validator modules.|
|`hook`|`BootstrapConfig`|The configuration for the hook module.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`init`|`bytes`|The prepared calldata for initNexusScoped.|


### getInitNexusWithSingleValidatorCalldata

Prepares calldata for the initNexusWithSingleValidator function.


```solidity
function getInitNexusWithSingleValidatorCalldata(BootstrapConfig calldata validator) external view returns (bytes memory init);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`validator`|`BootstrapConfig`|The configuration for the validator module.|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`init`|`bytes`|The prepared calldata for initNexusWithSingleValidator.|


# BootstrapConfig

Provides configuration and initialization for Nexus smart accounts.


```solidity
struct BootstrapConfig {
    address module;
    bytes data;
}
```

