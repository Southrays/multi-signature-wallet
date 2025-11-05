# 🔐 MultiSig Wallet Smart Contract

A decentralized **Multi-Signature Wallet** built with **Solidity** and deployed on the **Ethereum Sepolia Testnet**.  
This contract allows a group of trusted owners to **collectively manage and withdraw ETH** from a shared wallet.  
A minimum of **5 out of 7 owners** must approve any withdrawal, addition, or removal of an owner before execution.

---

## 🚀 Deployment Details

- **Network:** Ethereum Sepolia Testnet  
- **Contract Address:** [`0x574E6544Cd695fB7C60E780097268EE5E9033A1D`](https://sepolia.etherscan.io/address/0x574E6544Cd695fB7C60E780097268EE5E9033A1D)  
- **Compiler Version:** `^0.8.19`
- **Framework:** [Foundry](https://book.getfoundry.sh/)
- **License:** MIT

---

## ⚙️ Features

### 💰 Fund Management
- Only registered owners can deposit ETH into the wallet.
- ETH deposits are tracked via the `Deposits` event.
- Withdrawals can only be executed after **5 approvals** from other owners.

### 🧾 Transaction Requests
- Any owner or user can request a withdrawal specifying an amount.
- Each request is stored and awaits collective approvals.
- Once **5 approvals** are reached, the requester can withdraw the approved amount.

### 🧍 Owner Management
- Owners can **request to add or remove** another owner.
- Each request must receive **5 approvals** before being executed.
- The contract enforces a **maximum of 7** and **minimum of 5** owners.

### 🔒 Security
- Protected by **ReentrancyGuard** to prevent reentrancy attacks.
- All sensitive actions restricted to verified owners only.
- Uses multi-layered approvals to prevent single-user control.

### 📊 Transparency
- All deposits, withdrawals, owner changes, and approvals emit on-chain events.
- Users can track progress of any transaction or ownership request.

---

## 📜 Smart Contract Overview

### Key Functions

| Function | Description |
|-----------|--------------|
| `fund()` | Allows any owner to deposit ETH into the wallet. |
| `withdrawRequest(uint256 amount)` | Creates a new withdrawal request awaiting approval. |
| `approveWithdraw(uint256 txIndex)` | Approves a pending withdrawal by an owner. |
| `withdraw(uint256 txIndex)` | Executes an approved withdrawal if 5 approvals are reached. |
| `requestAddOwner(address user)` | Creates a request to add a new owner. |
| `approveAddOwner(uint256 requestIndex)` | Approves a pending add-owner request. |
| `addOwner(uint256 requestIndex)` | Executes addition of a new owner after enough approvals. |
| `requestRemoveOwner(address owner)` | Creates a request to remove an existing owner. |
| `approveRemoveOwner(uint256 requestIndex)` | Approves a pending remove-owner request. |
| `removeOwner(uint256 requestIndex)` | Executes removal of an owner after approvals. |

---

## 🔎 View Functions

| Function | Description |
|-----------|--------------|
| `getOwners()` | Returns all current wallet owners. |
| `getATransaction(uint256)` | Fetch details of a specific transaction. |
| `getAllTransactionsCount()` | Returns the total number of transactions. |
| `allPendingTransactions()` | Lists all pending (uncompleted) transactions. |
| `getAddOwnerRequest(uint256)` | Returns details of an add-owner request. |
| `getRemoveOwnerRequest(uint256)` | Returns details of a remove-owner request. |
| `viewTransactionApprovals(uint256)` | Shows how many owners have approved a transaction. |
| `approvedBy(address, uint256)` | Checks if a specific owner has approved a transaction. |
| `checkIfOwner(address)` | Returns `true` if an address is an owner. |

---

## 🔒 Access Control

| Role | Permissions |
|------|--------------|
| **Owners** | Can fund, request withdrawals, approve requests, and manage ownership. |
| **Non-Owners** | Cannot deposit, approve, or withdraw. Any call to owner-only functions reverts. |

---

## 🧪 Testing

This project uses **Foundry (Forge)** for testing.

### Run all tests:
```bash
forge test
