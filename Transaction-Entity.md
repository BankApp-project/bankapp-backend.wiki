## Overview
The `Transaction` entity represents a financial operation between accounts, such as a transfer, deposit, or withdrawal. This guide explains how to programmatically create and manage `Transaction` instances within the banking application backend.

## Entity Structure
The entity is a Jakarta Persistence entity mapped to the "transactions" table with the following key attributes:
- **Identity**: Auto-generated ID.
- **Participants**: Source and/or destination `Account` entities.
- **Transaction Details**: Amount, title, type (e.g., `TRANSFER_OWN`, `DEPOSIT`), and status (e.g., `NEW`, `COMPLETED`).
- **Auditing**: Creation date, automatically set upon persistence.

## Creation Methods
### 1. Service-Based Creation (Recommended)
The preferred method for creating and persisting `Transaction` instances is a two-step process: first, build the transaction object using a `Builder`, then register it via the `TransactionService`.

```java
// Example: Creating and registering a transfer transaction
// 1. Fetch participating accounts
Account sourceAccount = accountService.getAccountByIban(sourceIban);
Account destinationAccount = accountService.getAccountByIban(destinationIban);

// 2. Build the transaction object
Transaction transfer = Transaction.buildTransfer()
    .from(sourceAccount)
    .to(destinationAccount)
    .withAmount(new BigDecimal("100.00"))
    .withTitle("Monthly Rent")
    .build();

// 3. Register the transaction via the service
Transaction registeredTransaction = transactionService.registerTransaction(transfer);
```

This method ensures that:
- The transaction is fully validated against business rules (e.g., sufficient funds, valid accounts) by the `TransactionValidator`.
- The transaction is saved to the database within a transactional context.
- The correct transaction type (e.g., `TRANSFER_OWN`, `TRANSFER_INTERNAL`) is automatically determined.
- `OWN_TRANSFER` type transactions may be processed immediately upon registration.

### 2. Builder Pattern (Internal Use)
For internal operations or unit testing, `Transaction` instances can be created directly using the Builder pattern. This method only constructs the object in memory and does **not** persist it.

```java
// Create a Withdrawal transaction object using its builder
Transaction withdrawal = Transaction.buildWithdrawal()
    .from(sourceAccount)
    .withAmount(new BigDecimal("50.00"))
    .withTitle("ATM Withdrawal")
    .build();

// Note: Manual registration and persistence is required
transactionService.registerTransaction(withdrawal);
```

## Important Notes
- **Validation**: All transactions registered via `TransactionService` are rigorously validated. Validation checks include sufficient funds, positive non-zero amount, and consistency between transaction type and specified accounts (e.g., a deposit must have a destination account).
- **Status Management**: New transactions are created with a `NEW` status. This status is managed internally by the system.
- **Deletion Policy**: A transaction can only be deleted via `TransactionCommandService.deleteTransactionById()` if its status is `NEW`.
- **Automatic Date**: The `date` field is automatically populated with the current timestamp when the transaction is first persisted.
- **Automatic Type Resolution**: For transfers, the `TransactionType` (`TRANSFER_OWN`, `TRANSFER_INTERNAL`, `TRANSFER_EXTERNAL`) is automatically resolved by analyzing the source and destination account IBANs.
- **Sufficient Funds Check**: The `TransactionValidator` will throw an `InsufficientFundsException` if the source account balance is less than the transaction amount. This check is performed during the `registerTransaction` call.
- **Immediate Processing**: Transactions of type `TRANSFER_OWN` are processed synchronously and immediately upon registration. Other transaction types are queued for later processing.

## Best Practices
1.  Always use the appropriate static builder method (`Transaction.buildTransfer()`, `buildDeposit()`, `buildWithdrawal()`) to construct a new `Transaction`.
2.  Always use `TransactionService.registerTransaction()` to save a transaction. This guarantees that all business rules and validations are applied.
5.  Never modify a `Transaction`'s status or date directly. These fields are managed by the application logic.