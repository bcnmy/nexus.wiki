# ModeLib
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/30ec58b1fc297ae7b135dc1da4a241df49d466b4/contracts/lib/ModeLib.sol)

*ModeLib is a helper library to encode/decode ModeCodes*


## Functions
### decode


```solidity
function decode(ExecutionMode mode)
    internal
    pure
    returns (CallType _calltype, ExecType _execType, ModeSelector _modeSelector, ModePayload _modePayload);
```

### decodeBasic


```solidity
function decodeBasic(ExecutionMode mode) internal pure returns (CallType _calltype, ExecType _execType);
```

### encode


```solidity
function encode(CallType callType, ExecType execType, ModeSelector mode, ModePayload payload) internal pure returns (ExecutionMode);
```

### encodeSimpleBatch


```solidity
function encodeSimpleBatch() internal pure returns (ExecutionMode mode);
```

### encodeSimpleSingle


```solidity
function encodeSimpleSingle() internal pure returns (ExecutionMode mode);
```

### encodeTrySingle


```solidity
function encodeTrySingle() internal pure returns (ExecutionMode mode);
```

### encodeTryBatch


```solidity
function encodeTryBatch() internal pure returns (ExecutionMode mode);
```

### encodeCustom


```solidity
function encodeCustom(CallType callType, ExecType execType) internal pure returns (ExecutionMode mode);
```

### getCallType


```solidity
function getCallType(ExecutionMode mode) internal pure returns (CallType calltype);
```

