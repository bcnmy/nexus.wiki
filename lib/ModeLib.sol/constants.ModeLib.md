# Constants
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/lib/ModeLib.sol)

### CALLTYPE_SINGLE

```solidity
CallType constant CALLTYPE_SINGLE = CallType.wrap(0x00);
```

### CALLTYPE_BATCH

```solidity
CallType constant CALLTYPE_BATCH = CallType.wrap(0x01);
```

### CALLTYPE_STATIC

```solidity
CallType constant CALLTYPE_STATIC = CallType.wrap(0xFE);
```

### CALLTYPE_DELEGATECALL

```solidity
CallType constant CALLTYPE_DELEGATECALL = CallType.wrap(0xFF);
```

### EXECTYPE_DEFAULT

```solidity
ExecType constant EXECTYPE_DEFAULT = ExecType.wrap(0x00);
```

### EXECTYPE_TRY

```solidity
ExecType constant EXECTYPE_TRY = ExecType.wrap(0x01);
```

### MODE_DEFAULT

```solidity
ModeSelector constant MODE_DEFAULT = ModeSelector.wrap(bytes4(0x00000000));
```

### MODE_OFFSET

```solidity
ModeSelector constant MODE_OFFSET = ModeSelector.wrap(bytes4(keccak256("default.mode.offset")));
```

