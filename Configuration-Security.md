# Configuration and Security

This document outlines the key configuration settings for the Nexus project and details our CI/CD workflow, versioning, and security practices to ensure robust and secure development. We maintain high standards in security, gas optimization, and code style, adhering to strict processes.

## Contents

- [Configuration and Security](#configuration-and-security)
  - [Contents](#contents)
  - [Compiler and Optimization Settings](#compiler-and-optimization-settings)
  - [Entrypoint Deployment](#entrypoint-deployment)
  - [Semantic Versioning (SemVer)](#semantic-versioning-semver)
  - [Gitflow Workflow](#gitflow-workflow)
  - [Continuous Integration (CI)](#continuous-integration-ci)
  - [Security Practices](#security-practices)
    - [Security Audits](#security-audits)
    - [Gas Audits](#gas-audits)
    - [Advanced Security Features](#advanced-security-features)

<a name="compiler-and-optimization-settings"></a>
## Compiler and Optimization Settings

- **Solidity Compiler Version**: The project uses Solidity version **`0.8.27`**. This specific version is chosen for its stability, latest features, and compatibility with the project's smart contracts.

> [!NOTE]
> Solidity 0.8.27 introduces custom error types with the `require` statement, which enhances error handling and debugging. As per the recommendations from the Solidity team, using the latest version ensures the best security, features, and optimization.

- **EVM Version**: The Ethereum Virtual Machine (EVM) version is set to **`cancun`**. This EVM version includes features and optimizations compatible with the Solidity compiler version in use.

- **Intermediate Representation (IR)**: The **`via-ir`** option is enabled. This setting uses the Intermediate Representation (IR) pipeline, which provides advanced optimizations and improved debugging capabilities.

> [!TIP]
> **Advantages of `via-ir`:**
> - Optimized bytecode, leading to more efficient contracts.
> - Enhanced debugging capabilities for easier identification of issues.
> - Better security through improved analysis during compilation.
> - Future-proofing with easier integration of future compiler features.

- **Optimizer Enabled**: The optimizer is enabled (**`true`**) to reduce gas costs and improve contract efficiency.
- **Optimizer Runs**: The number of optimizer runs is set to **`1,000,000`**, balancing between code efficiency and deployment cost.

> [!IMPORTANT]
> Enabling the optimizer and setting it to a high number of runs ensures that the smart contracts are gas-efficient, which is crucial for cost-effective deployment and operation.

<a name="entrypoint-deployment"></a>
## Entrypoint Deployment

The **EntryPoint** contract is deployed at the same address ([0x0000000071727De22E5E9d8BAf0edAc6f37da032](https://blockscan.com/address/0x0000000071727De22E5E9d8BAf0edAc6f37da032)) across all EVM chains for consistency. On new chains, the EntryPoint can be deployed using Nick's keyless method to achieve predictable addresses, facilitating easier integration and interoperability.

> [!IMPORTANT]
> Using the same EntryPoint address across all EVM chains ensures consistent and predictable behavior, simplifying integration for developers.

<a name="semantic-versioning"></a>
## Semantic Versioning (SemVer)

We use Semantic Versioning (SemVer) to manage the versions of our smart contracts and related software components. The versioning format is **MAJOR.MINOR.PATCH**, where:

- **MAJOR**: Indicates breaking changes that require a migration or upgrade.
- **MINOR**: Updates that affect the contract's bytecode, possibly changing the contract address.
- **PATCH**: Backward-compatible bug fixes and updates that do not affect the contract's bytecode or address.

> [!NOTE]
> All code that is not merged to the `dev` branch is not production-ready. Be cautious when using such code in a production environment.

<a name="gitflow-workflow"></a>
## Gitflow Workflow

Our development workflow follows the Gitflow model, which organizes branches and workflows for effective collaboration and release management. The main branches are:

- **main**: Contains production-ready code.
- **dev**: Integration branch for features and fixes.

Feature branches are created from `dev`, and release branches are created from `dev` before merging into `main`.

> [!TIP]
> Gitflow ensures a structured and organized workflow, allowing for parallel development and streamlined release processes.

<a name="continuous-integration"></a>
## Continuous Integration (CI)

We employ a robust CI pipeline using GitHub Actions to automate testing, linting, and code analysis. Below are the primary CI workflows:

- **PR Automation Workflow**: Ensures changes to `package.json` and `CHANGELOG.md` are included in PRs.
- **Branch Check**: Verifies branch naming conventions and merge rules.
- **Unified CI Workflow**: Runs tests, lints code, checks coverage, and performs security analysis.

> [!IMPORTANT]
> These workflows ensure that every pull request is thoroughly tested and adheres to our coding standards, maintaining high quality and security.

<a name="security-practices"></a>
## Security Practices

Security is paramount in our development process. We employ multiple strategies to ensure our codebase remains secure:

- **Static Analysis**: Tools like Slither and OpenZeppelin Code Inspector are integrated into our CI pipeline to identify potential security vulnerabilities.
- **Continuous Monitoring**: Regular audits and real-time monitoring of code changes ensure that any security issues are promptly identified and addressed.
- **Automated Testing**: Comprehensive unit tests, integration tests, and coverage reports ensure that new changes do not introduce vulnerabilities.

> [!TIP]
> We adhere to strict coding standards and practices as outlined in the [Solidity Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html).

### Security Audits

Our code has undergone extensive security audits by leading security firms, including:

- **OpenZeppelin**: Known for their extensive expertise in blockchain security.
- **Spearbit**: Renowned for their thorough and detailed audit processes.
- **Cyfrin**: Experts in smart contract security and blockchain solutions.

You can find all the audit reports in our [GitHub repository](https://github.com/bcnmy/nexus/tree/main/audits).

> [!WARNING]
> Always ensure you are using the latest audited version of the smart contracts to avoid any known vulnerabilities.

### Gas Audits

We have also undergone a round of gas audits with [Gaslite](https://www.gaslite.org/) to ensure the efficiency of our smart contracts. This helps in identifying and optimizing gas usage for better performance.

> [!NOTE]
> Regularly run gas audits to monitor and optimize gas usage for cost-effective operations.

### Advanced Security Features

Nexus supports various advanced security features, including the use of Web2 solutions such as OAuth and Passkey, and the ability to define custom security mechanisms like multisig wallets. These features enhance the security and usability of the Nexus platform.

> [!CAUTION]
> Although modular smart accounts are secure by design, the security of your account heavily depends on the modules you use. Always verify the security of any external modules before integrating them into your Nexus smart account.

By adhering to these practices and utilizing our robust CI/CD pipeline, we ensure that the Nexus project remains secure, efficient, and reliable for all users.