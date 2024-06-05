# Nexus - Access Control Documentation

### Table of Contents
- [Nexus - Access Control Documentation](#nexus---access-control-documentation)
    - [Table of Contents](#table-of-contents)
    - [**1. Introduction**](#1-introduction)
    - [**2. Deployment Strategy**](#2-deployment-strategy)
    - [**3. Access Control Mechanisms**](#3-access-control-mechanisms)
    - [**4. User Operation Validation**](#4-user-operation-validation)
    - [**5. Execution Permissions**](#5-execution-permissions)
    - [**6. Administrative Constants and Management**](#6-administrative-constants-and-management)
    - [**7. Documentation Requirements for Auditors**](#7-documentation-requirements-for-auditors)
    - [**8. Additional Technical Specifications**](#8-additional-technical-specifications)
    - [**9. Security Audits and Historical Performance**](#9-security-audits-and-historical-performance)
    - [**10. Technical Specifications and Contract Addresses**](#10-technical-specifications-and-contract-addresses)

### **1. Introduction**

This document provides a comprehensive overview of the access control measures implemented for the Nexus Smart Account, which complies with [**ERC-7579**](https://eips.ethereum.org/EIPS/eip-7579), [**ERC-4337**](https://eips.ethereum.org/EIPS/eip-4337), and other relevant standards on EVM-compatible blockchains. This documentation ensures transparency and clarity for auditors and users alike, outlining the stringent security and access control mechanisms in place.

### **2. Deployment Strategy**

> [!NOTE]  
> **UUPS Proxy Pattern:** The Nexus Smart Account is **UUPS upgradable** following [**ERC-1822**](https://eips.ethereum.org/EIPS/eip-1822) standards. This allows future upgrades while maintaining strong access control. Only the EntryPoint or the account itself can initiate an upgrade, ensuring unauthorized entities cannot alter the contract's logic.

> [!NOTE]  
> **Entrypoint Deployment:** The **EntryPoint** contract is deployed at the same address ([0x0000000071727De22E5E9d8BAf0edAc6f37da032](https://blockscan.com/address/0x0000000071727De22E5E9d8BAf0edAc6f37da032)) across all EVM chains for consistency. On new chains, the EntryPoint can be deployed using [**Nick's keyless method**](https://yamenmerhi.medium.com/nicks-method-ethereum-keyless-execution-168a6659479c) to achieve predictable addresses, facilitating easier integration and interoperability.

### **3. Access Control Mechanisms**

> [!CAUTION]  
> **Modifiers:**
> - **`onlyEntryPointOrSelf`**: Restricts function access to the **EntryPoint** or the **smart account** itself, preventing unauthorized calls.
> - **`onlyEntryPoint`**: Limits function access exclusively to the **EntryPoint**, ensuring that only the designated entry point can perform specific operations.
> - **`onlyExecutorModule`**: Ensures that only registered executor modules can call certain functions, providing an additional layer of security for transaction execution.

> [!NOTE]  
> **Module Registration:**
> - Modules are added by calling the `installModule` function, specifying the module type. This process includes checks to prevent the installation of duplicate or incompatible modules, ensuring that only valid and necessary modules are integrated into the smart account.

### **4. User Operation Validation**

> [!IMPORTANT]  
> **`validateUserOp` Function:** This function validates transactions by **verifying signatures** and **nonce alignment** before execution. It forwards the validation task to appropriate validator modules, ensuring that each transaction is authorized and correctly structured.

### **5. Execution Permissions**

> [!CAUTION]  
> **`executeFromExecutor` Function:**
> - Handles requests from executor modules, with additional security checks via hooks. This ensures that only authorized modules can initiate transactions and that each transaction is validated and securely executed.

### **6. Administrative Constants and Management**

> [!NOTE]  
> **Deployment and Management Strategy:** The contracts will be deployed using the UUPS proxy pattern to allow for controlled upgrades. The deployment and upgrades will be managed by a multisig wallet to ensure robust security and accountability. This strategy prevents unauthorized access and modifications, ensuring the integrity and security of the contracts.

### **7. Documentation Requirements for Auditors**

> [!IMPORTANT]  
> Auditors should note that the Nexus Smart Account is **UUPS upgradable** through strict controls. This documentation aims to prevent unnecessary inquiries and allows auditors to focus on the core security aspects, ensuring a thorough and efficient audit process.

### **8. Additional Technical Specifications**

> [!NOTE]  
> **Hooks:**
> - Hooks execute custom logic before and after certain operations. This modular approach allows for flexible and secure pre- and post-operation checks, enhancing the overall security framework.

> [!NOTE]  
> **Namespace Storage:** The Nexus Smart Account leverages [**ERC-7201**](https://eips.ethereum.org/EIPS/eip-7201) to prevent storage collision, maintaining state integrity and ensuring that different modules and operations do not interfere with each other's data.

### **9. Security Audits and Historical Performance**

> [!TIP]  
> Reputable firms like **OpenZeppelin**, **Spearbit**, and **Chainlight** are planned for audits to ensure the Nexus Smart Account meets high-security standards. These audits will focus on verifying the robustness of the access control mechanisms, ensuring that the smart account operates securely and as intended.

### **10. Technical Specifications and Contract Addresses**

> [!NOTE]  
> The Nexus Smart Account is **UUPS upgradable** with provisions for upgrades via proxies. Contract addresses will be provided upon deployment for auditor verification, ensuring transparency and facilitating the audit process.

---

**Access Control Documentation Status:**

> [!IMPORTANT]  
> **Yes**, there is comprehensive access control documentation available for auditors. This document details the access control mechanisms, deployment strategies, and administrative constants to ensure a thorough understanding of the security measures in place.

This documentation aims to streamline the audit process by providing clear and concise information on access control, enabling auditors to concentrate on the security aspects of the Nexus Smart Account.