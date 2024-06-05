# INexus
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/interfaces/INexus.sol)

**Inherits:**
[IERC4337Account](/contracts/interfaces/IERC4337Account.sol/interface.IERC4337Account.md), [IERC7579Account](/contracts/interfaces/IERC7579Account.sol/interface.IERC7579Account.md), [INexusEventsAndErrors](/contracts/interfaces/INexusEventsAndErrors.sol/interface.INexusEventsAndErrors.md)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Integrates ERC-4337 and ERC-7579 standards to manage smart accounts within the Nexus suite.

*Consolidates ERC-4337 user operations and ERC-7579 configurations into a unified interface for smart account management.
It extends both IERC4337Account and IERC7579Account, enhancing modular capabilities and supporting advanced contract architectures.
Includes error definitions for robust handling of common issues such as unsupported module types and execution failures.
The initialize function sets up the account with validators and configurations, ensuring readiness for use.*


## Functions
### initializeAccount

Initializes the smart account with a validator and custom data.

*This method sets up the account for operation, linking it with a validator and initializing it with specific data.
Can be called directly or via a factory.*


```solidity
function initializeAccount(bytes calldata initData) external payable;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`initData`|`bytes`|Encoded data used for the account's configuration during initialization.|


