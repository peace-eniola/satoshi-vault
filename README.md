# 🏦 **SatoshiVault Protocol**

**Unlock Bitcoin’s dormant value through decentralized, collateralized lending — built natively on Stacks.**

---

## 📘 Overview

**SatoshiVault** is a **Bitcoin-native lending protocol** that empowers BTC holders to access liquidity **without selling** their Bitcoin. By using **Stacks smart contracts**, users can **collateralize BTC**, borrow stablecoins, and retain ownership while maintaining exposure to Bitcoin’s upside potential.

The protocol emphasizes **trustless execution**, **transparent liquidation**, and **sovereign control**, ensuring that Bitcoin remains in user custody until loan closure.

---

## ⚙️ Key Features

* **BTC-Backed Loans:** Borrow stablecoins against your Bitcoin collateral without liquidation risk until thresholds are breached.
* **Trustless Liquidation Mechanism:** Automated liquidation safeguards the protocol against under-collateralized positions.
* **Oracle-Driven Pricing:** Real-time BTC price feeds ensure accurate loan-to-value ratios.
* **Configurable Parameters:** Admin-defined thresholds for collateral ratios, liquidation margins, and platform fees.
* **Complete Ownership:** Users retain control of their BTC throughout the lending cycle.

---

## 🧩 System Overview

The SatoshiVault Protocol operates as a **fully on-chain lending engine** leveraging Stacks smart contracts for secure, auditable, and non-custodial interactions.

### Core Actors

| Actor             | Description                                                                             |
| ----------------- | --------------------------------------------------------------------------------------- |
| **Borrower**      | Deposits BTC collateral and borrows stablecoins.                                        |
| **Admin / Owner** | Initializes and manages system-level parameters like collateral ratios and price feeds. |
| **Oracle**        | Supplies BTC and STX price data to maintain accurate valuations.                        |

---

## 🏗️ Contract Architecture

```
SatoshiVault.clar
│
├── CONSTANTS & ERROR CODES
│     Defines immutable protocol constants and standardized error codes.
│
├── DATA STORAGE
│     Persistent data structures for loans, user indices, and price feeds.
│
├── PRIVATE FUNCTIONS
│     Internal helpers for interest computation, collateral validation, and liquidation logic.
│
├── READ-ONLY FUNCTIONS
│     Transparent getters for loan, user, and platform state.
│
├── ADMIN FUNCTIONS
│     Restricted configuration functions for initialization and parameter updates.
│
└── CORE OPERATIONS
      Public entry points for collateral deposit, loan requests, repayment, and liquidation.
```

### Smart Contract Modules

| Module             | Responsibility                                                            |
| ------------------ | ------------------------------------------------------------------------- |
| **Platform State** | Tracks platform initialization, collateral ratios, and liquidity metrics. |
| **Loan Registry**  | Records all loan instances, borrower data, and loan statuses.             |
| **User Index**     | Maps borrowers to their active loans for fast retrieval.                  |
| **Oracle Feeds**   | Stores verified asset price data for BTC/STX valuation.                   |

---

## 🔄 Loan Lifecycle & Data Flow

### 1. **Platform Initialization**

Admin initializes platform parameters:

* `minimum-collateral-ratio`
* `liquidation-threshold`
* Initial oracle price feeds

### 2. **Deposit Collateral**

User deposits BTC collateral via wrapped Bitcoin (e.g., xBTC).
The total collateral value is added to `total-btc-locked`.

### 3. **Request Loan**

User calls `request-loan(collateral, loan-amount)`

* System checks collateral ratio using real-time BTC price.
* If valid, new loan entry is stored in the `loans` map.
* Loan ID is linked to the user in `user-loans`.

### 4. **Interest Accrual**

Interest is calculated dynamically via:

```clarity
calculate-interest(principal, rate, blocks)
```

based on the number of blocks since loan creation or last calculation.

### 5. **Repayment**

User repays the owed amount (principal + interest).

* Loan status transitions to `"repaid"`.
* Collateral is released.
* User’s loan index is updated.

### 6. **Liquidation (Automatic / Triggered)**

If collateral ratio falls below threshold:

* Loan is flagged for liquidation.
* Collateral is reclaimed to protocol reserves.
* Borrower’s position is cleared from the active list.

---

## 📊 Data Structures

| Data Structure         | Description                                                                      |
| ---------------------- | -------------------------------------------------------------------------------- |
| `loans`                | Stores loan metadata including borrower, collateral, principal, and loan status. |
| `user-loans`           | Tracks up to 10 active loan IDs per user.                                        |
| `collateral-prices`    | Maintains current asset-to-USD price mapping.                                    |
| `platform-initialized` | Boolean flag to ensure single initialization.                                    |

---

## 🧮 Key Parameters

| Variable                   | Description                                     | Default |
| -------------------------- | ----------------------------------------------- | ------- |
| `minimum-collateral-ratio` | Minimum collateral ratio required for new loans | 150%    |
| `liquidation-threshold`    | Ratio below which positions are liquidated      | 120%    |
| `platform-fee-rate`        | Platform service fee in %                       | 1%      |
| `interest-rate`            | Loan interest rate (fixed per contract)         | 5%      |

---

## 🔐 Security Considerations

* **Immutable Contract Owner**: Ownership set at deployment to prevent unauthorized modifications.
* **Strict Validation**: All input parameters and loan IDs undergo validation.
* **Fail-Safe Liquidation**: Ensures system solvency during volatile market conditions.
* **Oracle Price Integrity**: Prices can only be updated by the contract owner or trusted oracle.

---

## 🧠 Example Interactions

### Initialize Platform

```clarity
(contract-call? .satoshi-vault initialize-platform)
```

### Update BTC Price

```clarity
(contract-call? .satoshi-vault update-price-feed "BTC" u68000000000)
```

### Request Loan

```clarity
(contract-call? .satoshi-vault request-loan u100000 u50000)
```

### Repay Loan

```clarity
(contract-call? .satoshi-vault repay-loan u1 u52000)
```

---

## 🧱 Future Extensions

* Multi-collateral support (STX, sBTC, wrapped assets)
* Dynamic interest rate model based on utilization
* DAO-based governance for parameter tuning
* Integration with decentralized stablecoins (e.g., USDA, stSTX)

---

## 🧾 License

This protocol is open-sourced under the **MIT License**.
