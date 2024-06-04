# IStorage
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/base/IStorage.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Provides structured storage for Modular Smart Account under the Nexus suite, compliant with ERC-7579 and ERC-4337.

*Manages structured storage using SentinelListLib for validators and executors, and a mapping for fallback handlers.
This interface utilizes ERC-7201 storage location practices to ensure isolated and collision-resistant storage spaces within smart contracts.
It is designed to support dynamic execution and modular management strategies essential for advanced smart account architectures.*


## Structs
### AccountStorage
Struct storing validators and executors using Sentinel lists, and fallback handlers via mapping.


```solidity
struct AccountStorage {
    SentinelListLib.SentinelList validators;
    SentinelListLib.SentinelList executors;
    mapping(bytes4 => FallbackHandler) fallbacks;
    IHook hook;
}
```

### FallbackHandler
Defines a fallback handler with an associated handler address and a call type.


```solidity
struct FallbackHandler {
    address handler;
    CallType calltype;
}
```

