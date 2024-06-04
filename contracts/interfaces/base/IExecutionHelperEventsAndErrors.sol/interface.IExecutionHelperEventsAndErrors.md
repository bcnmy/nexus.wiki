# IExecutionHelperEventsAndErrors
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/interfaces/base/IExecutionHelperEventsAndErrors.sol)

**Authors:**
@livingrockrises | Biconomy | chirag@biconomy.io, @aboudjem | Biconomy | adam.boudjemaa@biconomy.io, @filmakarov | Biconomy | filipp.makarov@biconomy.io, @zeroknots | Rhinestone.wtf | zeroknots.eth
Special thanks to the Solady team for foundational contributions: https://github.com/Vectorized/solady

Interface for defining events and errors related to transaction execution processes within smart accounts.

*This interface defines events and errors used by execution manager to handle and report the operational status of smart account transactions.
It is a part of the Nexus suite of contracts aimed at implementing flexible and secure smart account operations.*


## Events
### TryExecuteUnsuccessful
Event emitted when a transaction fails to execute successfully.


```solidity
event TryExecuteUnsuccessful(uint256 batchExecutionindex, bytes result);
```

