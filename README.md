# 🛡️ KrestKeep: Automated Rent Reclamation Terminal

> A safety-first Solana utility for monitoring and reclaiming rent-locked SOL from abandoned Krest Node accounts.

KrestKeep is a hybrid, non-custodial terminal designed for Krest operators who need to monitor, identify, and reclaim SOL locked in unused accounts.

It combines a visual dashboard for manual recovery with an automated background workflow for continuous monitoring.

---

## 🚨 The Problem: The "Silent Leak" in Krest Nodes

Krest nodes facilitate gasless transactions by sponsoring accounts and wrapping SOL.

While this creates a seamless user experience, it can introduce an operational cost: **Rent Leakage**.

When a Krest node or relayer operates, it may create temporary accounts such as:

1. **Temporary wSOL Accounts** — used during SOL wrapping and unwrapping.
2. **Token Accounts** — created for intermediate transfers and token operations.

If a transaction fails or an account-cleanup instruction is missed, these accounts can remain open on-chain.

Each account can lock SOL as **rent**.

For a high-volume operator, thousands of unused accounts can silently lock a meaningful amount of SOL in the treasury.

---

## ⚡ The Solution: KrestKeep

**KrestKeep** provides a unified solution for monitoring and reclaiming unused account rent.

### 1. Manual Command Center

A dark, terminal-inspired dashboard that allows operators to:

- Connect their Solana wallet
- Scan associated token accounts
- Detect potentially recoverable accounts
- Review account information
- Inspect transaction details
- Apply safety checks
- Reclaim eligible rent

### 2. 🤖 Headless Autopilot

KrestKeep also supports automated monitoring through a scheduled backend workflow.

The automated worker can periodically:

- Scan for potential rent leakage
- Apply the same safety principles
- Identify eligible accounts
- Process supported reclamation operations
- Run without requiring the dashboard to remain open

---

# ✨ Key Features

## 🤖 Zero-Touch Automation

KrestKeep includes a GitHub Actions workflow that can periodically trigger the automated recovery process.

The workflow can be scheduled to run at regular intervals, allowing operators to continuously monitor their accounts.

---

## 🕵️ Deep-Scan Logic

KrestKeep inspects token accounts associated with the connected operator wallet.

Potentially recoverable accounts include:

- Empty token accounts
- Empty wrapped SOL accounts
- Accounts below the configured rent threshold

---

## 🛡️ Safe Mode Protocol

KrestKeep does not blindly close every account that appears empty.

Before an account is considered eligible for reclamation, its recent transaction history is inspected.

If an account has been active recently, the safety layer can exclude it from the reclamation process.

The current protection window is configured around **24 hours of recent activity**.

This helps reduce the possibility of interfering with accounts that may still be involved in active operations.

---

## 🔋 Batch Processing

Eligible accounts can be processed in batches.

Batch processing reduces the number of individual transactions required and makes large-scale rent recovery more efficient.

---

## 👛 Non-Custodial Design

KrestKeep is designed around wallet-controlled operations.

The dashboard does not require users to transfer their SOL into a platform-controlled wallet.

For manual operations, supported transactions are signed by the connected wallet.

---

# 🧠 How It Works

```text
                 ┌──────────────────────┐
                 │       KrestKeep      │
                 └──────────┬───────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
     ┌──────────────────┐       ┌──────────────────┐
     │  Web Dashboard   │       │ Automated Worker │
     │ React + TypeScript│      │ GitHub Actions   │
     └─────────┬────────┘       └─────────┬────────┘
               │                          │
               └────────────┬─────────────┘
                            ▼
                  ┌────────────────────┐
                  │    Solana RPC      │
                  │      Network       │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │  Operator Accounts│
                  └────────────────────┘
