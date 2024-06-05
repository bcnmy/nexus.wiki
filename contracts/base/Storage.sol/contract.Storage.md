# Storage
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/base/Storage.sol)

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
bytes32 private constant _STORAGE_LOCATION = 0x00000000000000000000000000000006e7cbd8cb82505941fba30d1eb5b82f00;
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


