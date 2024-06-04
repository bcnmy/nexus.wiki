# Execution
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/types/DataTypes.sol)

Struct to encapsulate execution data for a transaction


```solidity
struct Execution {
    address target;
    uint256 value;
    bytes callData;
}
```

