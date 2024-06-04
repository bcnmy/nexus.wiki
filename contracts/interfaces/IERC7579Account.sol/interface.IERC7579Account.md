# IERC7579Account
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/IERC7579Account.sol)

**Inherits:**
[IAccountConfig](/contracts/interfaces/base/IAccountConfig.sol/interface.IAccountConfig.md), [IExecutionHelper](/contracts/interfaces/base/IExecutionHelper.sol/interface.IExecutionHelper.md), [IModuleManager](/contracts/interfaces/base/IModuleManager.sol/interface.IModuleManager.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

This interface integrates the functionalities required for a modular smart account compliant with ERC-7579 and ERC-4337 standards.

*Combines configurations and operational management for smart accounts, bridging IAccountConfig, IExecutionHelper, and IModuleManager.
Interfaces designed to support the comprehensive management of smart account operations including execution management and modular configurations.*


## Functions
### isValidSignature

*Validates a smart account signature according to ERC-1271 standards.
This method may delegate the call to a validator module to check the signature.*


```solidity
function isValidSignature(bytes32 hash, bytes calldata data) external view returns (bytes4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`hash`|`bytes32`|The hash of the data being validated.|
|`data`|`bytes`|The signed data to validate.|


