# Execution
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/types/DataTypes.sol)

Struct to encapsulate execution data for a transaction


```solidity
struct Execution {
    address target;
    uint256 value;
    bytes callData;
}
```

