# ExecLib
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/lib/ExecLib.sol)

**Author:**
zeroknots.eth | rhinestone.wtf
Helper Library for decoding Execution calldata
malloc for memory allocation is bad for gas. use this assembly instead


## Functions
### decodeBatch


```solidity
function decodeBatch(bytes calldata callData) internal pure returns (Execution[] calldata executionBatch);
```

### encodeBatch


```solidity
function encodeBatch(Execution[] memory executions) internal pure returns (bytes memory callData);
```

### decodeSingle


```solidity
function decodeSingle(bytes calldata executionCalldata) internal pure returns (address target, uint256 value, bytes calldata callData);
```

### encodeSingle


```solidity
function encodeSingle(address target, uint256 value, bytes memory callData) internal pure returns (bytes memory userOpCalldata);
```

