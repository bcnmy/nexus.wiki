# Project Configuration

This document outlines the key configuration settings for the Nexus project, focusing on the settings crucial for production environments.

## Contents

- [Project Configuration](#project-configuration)
  - [Contents](#contents)
    - [**Compiler and Optimization Settings**](#compiler-and-optimization-settings)
    - [**Optimization**](#optimization)

<a name="CompilerOptimization"/>

### **Compiler and Optimization Settings**

- **Solidity Compiler Version**: The project uses Solidity version **`0.8.26`**. This specific version is chosen for its stability and compatibility with the project's smart contracts.
- **EVM Version**: The Ethereum Virtual Machine (EVM) version is set to **`paris`**. This EVM version includes features and optimizations compatible with the Solidity compiler version in use.
- **Intermediate Representation (IR)**: The **`via-ir`** option is enabled. This setting uses the Intermediate Representation (IR) pipeline, which provides advanced optimizations and improved debugging capabilities.

> [!TIP]
> **Advantages of `via-ir`:**
> - Optimized bytecode, leading to more efficient contracts.
> - Enhanced debugging capabilities for easier identification of issues.
> - Better security through improved analysis during compilation.
> - Future-proofing with easier integration of future compiler features.

<a name="Optimization"/>

### **Optimization**

- **Optimizer Enabled**: The optimizer is enabled (**`true`**) to reduce gas costs and improve contract efficiency.
- **Optimizer Runs**: The number of optimizer runs is set to **`1,000,000`**, balancing between code efficiency and deployment cost.
