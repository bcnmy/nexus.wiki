# Nexus - Modular Smart Account Documentation

## Project Overview

Our **Smart Account architecture** is designed to maximize flexibility and efficiency, fully embracing the [ERC-7579 standard](https://eips.ethereum.org/EIPS/eip-7579). This standard supports the development of **interoperable** and **customizable** smart contract accounts. These accounts can easily integrate various external modules to enhance their capabilities.

![Nexus-logo](https://github.com/bcnmy/nexus/assets/22845388/fd6c8018-7c35-4c88-8dc1-1df4a0d067f5)


This modular approach is a key component of the broader shift towards **Account Abstraction** as specified in [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337). It transforms user accounts to operate more like smart contracts, which can execute complex, programmable actions seamlessly.

### Account Abstraction and Modular Design

*Account Abstraction* makes using the blockchain as straightforward as using a regular app by hiding the complexities of transaction signing and management. Our *modular smart account* architecture builds on this idea by allowing for custom transaction logic. This adaptability ensures that users can tailor their blockchain interactions to their specific needs while maintaining the consistency provided by standardization.

### Addressing Industry Challenges

Currently, the blockchain ecosystem is fragmented, with different smart account implementations leading to issues like **vendor lock-in** and **low interoperability**. This fragmentation makes it difficult for developers to create apps that work seamlessly across various platforms and prevents users from interacting smoothly with multiple decentralized applications (dApps) through a single account interface.

Our approach tackles these challenges by:
- **Promoting Interoperability**: We ensure that components like validators, executors, fallback handlers, and hooks are interchangeable across various smart accounts.
- **Reducing Vendor Lock-in**: Our framework allows users and developers to switch between account providers easily, minimizing disruption and costs.
- **Encouraging Innovation**: We set basic standards for interfaces and behaviors that must be followed, while also supporting the integration of advanced features through optional modules and hooks.


## **Project Structure**

Our project is organized into directories that group related functionalities, enhancing maintainability and scalability.

![Modular Smart Account - Diagram](https://github.com/bcnmy/erc7579-modular-smart-account/assets/22845388/f5d2c1f7-3a25-4d9d-bec3-fc18e536e2f4)

### **Root Contracts**

- **`SmartAccount.sol`**: This is the main contract that implements the modular smart account system, integrating various functionalities to provide a robust execution environment.

### **Base Contracts**

These contracts form the foundation that supports operations in the `SmartAccount.sol`:

- **`BaseAccount.sol`**: Offers core account functionalities extended by other contracts.
- **`ExecutionHelper.sol`**: Provides utilities for executing transaction batches and handling errors.
- **`ModuleManager.sol`**: Manages modules within the smart account, including their installation and removal.
- **`Storage.sol`**: Uses EIP-7201 to manage contract state securely and efficiently, ensuring safe upgrades and state integrity.

### **Interfaces**

These contracts define consistent interfaces for the system components:

- **`IBicoMSA.sol`**: Outlines functionalities like module management and transaction execution for the main smart account.
- **`IERC4337Account.sol`** and **`IERC7579Account.sol`**: Define standard functions expected from accounts following these specifications.

## Execution Modes Explained

Execution modes define how transactions are processed by the smart account. Each mode encapsulates specific operational details, ensuring transactions are executed according to the desired context.

### Call Types

1. **Single Call (`0x00`)**:
   - Executes a single transaction.
   - Reverts on failure if not configured for error handling.

2. **Batch Call (`0x01`)**:
   - Executes multiple transactions as a batch.
   - Supports configurations to either revert all transactions if one fails or to continue processing subsequent transactions regardless of individual failures.

3. **Delegate Call (`0xff`)**:
   - Executes code in the context of another contract.
   - Requires careful security considerations to prevent vulnerabilities.

### Exec Types

- **Normal Execution (`0x00`)**: Transactions revert on failure.
- **Try-Catch Execution (`0x01`)**: Transactions capture errors without reverting, allowing alternative error handling logic.

### Mode Composition

Execution mode is a `bytes32` value structured as follows:

| Component      | Size (bytes) | Description                      |
|----------------|--------------|----------------------------------|
| CallType       | 1            | Type of call (single, batch, delegate) |
| ExecType       | 1            | Execution behavior (normal, try-catch) |
| Unused         | 4            | Reserved for future use          |
| ModeSelector   | 4            | Custom mode selector for additional configurations |
| ModePayload    | 22           | Data supporting execution specifics |

## Overview of Modules

Modules are integral components of our smart contract system, each serving specific roles to enhance functionality and security. Below is a concise overview of each module type:

### **Validators**
- **Purpose**: Validate transactions against set criteria before execution.
- **Benefits**: Increases security and ensures compliance with operational rules.

### **Executors**
- **Purpose**: Handle the execution of transactions.
- **Benefits**: Ensures that transactions are processed accurately according to predefined logic.

### **Fallback Handlers**
- **Purpose**: Manage calls to undefined functions within the contract.
- **Benefits**: Provides a default response to unexpected calls, enhancing contract robustness.

### **Hooks**
- **Purpose**: Execute additional procedures before or after the main transaction logic.
- **Benefits**: Useful for tasks like logging events, performing validations, or making conditional checks. These are optional but can significantly enhance functionality when used.

Each module type is designed to operate within its scope while contributing to the overall flexibility and security of the smart account framework.

## Security and Best Practices

Implementing smart contracts, particularly those with modular and delegatable capabilities, demands rigorous security measures:

- **Caution with `delegatecall`**: Ensure only trusted contracts are interacted with to prevent execution of malicious code.
- **Reentrancy Guards**: Protect state-changing functions to prevent unwanted external reentrancy.
- **Error Handling**: Implement comprehensive error handling especially for modular functions that can potentially fail during initialization or execution.

## Community Participation

Feedback, contributions, and discussions are highly encouraged to continuously improve and adapt our smart contract system. Proposals for extensions or enhancements to the ERC-7579 standard are welcomed as part of our commitment to fostering an open and collaborative ecosystem.

For more detailed information or specific code implementations, please refer to the source code or reach out to our development team directly. This documentation aims to be a starting point for developers looking to understand or integrate our system into their applications.