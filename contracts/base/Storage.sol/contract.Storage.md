# Storage
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/base/Storage.sol)

**Inherits:**
[IStorage](/contracts/interfaces/base/IStorage.sol/interface.IStorage.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Manages isolated storage spaces for Modular Smart Account in compliance with ERC-7201 standard to ensure collision-resistant storage.

*Implements the ERC-7201 namespaced storage pattern to maintain secure and isolated storage sections for different states within Nexus suite.*


## State Variables
### _STORAGE_LOCATION

```solidity
bytes32 private constant _STORAGE_LOCATION = 0x0bb70095b32b9671358306b0339b4c06e7cbd8cb82505941fba30d1eb5b82f00;
```


## Functions
### _getAccountStorage

*Utilizes ERC-7201's namespaced storage pattern for isolated storage access. This method computes
the storage slot based on a predetermined location, ensuring collision-resistant storage for contract states.*


```solidity
function _getAccountStorage() internal pure returns (AccountStorage storage $);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`$`|`AccountStorage`|The proxy to the `AccountStorage` struct, providing a reference to the namespaced storage slot.|


