# ExecutionMode
[Git Source](https://github.com/bcnmy/erc7579-modular-smart-account/blob/ccea2927280089e2b6b99b6195a12be350637244/contracts/lib/ModeLib.sol)

**Author:**
zeroknots.eth | rhinestone.wtf
To allow smart accounts to be very simple, but allow for more complex execution, A custom mode
encoding is used.
Function Signature of execute function:
function execute(ExecutionMode mode, bytes calldata executionCalldata) external payable;
This allows for a single bytes32 to be used to encode the execution mode, calltype, execType and
context.
NOTE: Simple Account implementations only have to scope for the most significant byte. Account  that
implement
more complex execution modes may use the entire bytes32.
|--------------------------------------------------------------------|
| CALLTYPE  | EXECTYPE  |   UNUSED   | ModeSelector  |  ModePayload  |
|--------------------------------------------------------------------|
| 1 byte    | 1 byte    |   4 bytes  | 4 bytes       |   22 bytes    |
|--------------------------------------------------------------------|
CALLTYPE: 1 byte
CallType is used to determine how the executeCalldata paramter of the execute function has to be
decoded.
It can be either single, batch or delegatecall. In the future different calls could be added.
CALLTYPE can be used by a validation module to determine how to decode <userOp.callData[36:]>.
EXECTYPE: 1 byte
ExecType is used to determine how the account should handle the execution.
It can indicate if the execution should revert on failure or continue execution.
In the future more execution modes may be added.
Default Behavior (EXECTYPE = 0x00) is to revert on a single failed execution. If one execution in
a batch fails, the entire batch is reverted
UNUSED: 4 bytes
Unused bytes are reserved for future use.
ModeSelector: bytes4
The "optional" mode selector can be used by account vendors, to implement custom behavior in
their accounts.
the way a ModeSelector is to be calculated is bytes4(keccak256("vendorname.featurename"))
this is to prevent collisions between different vendors, while allowing innovation and the
development of new features without coordination between ERC-7579 implementing accounts
ModePayload: 22 bytes
Mode payload is used to pass additional data to the smart account execution, this may be
interpreted depending on the ModeSelector
ExecutionCallData: n bytes
single, delegatecall or batch exec abi.encoded as bytes


```solidity
type ExecutionMode is bytes32;
```

