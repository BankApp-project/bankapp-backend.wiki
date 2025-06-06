## Overview
The entity represents a bank account in the system, associated with a single user and identified by a unique IBAN. This guide explains how to programmatically create Account instances within the banking application backend. `Account`
## Entity Structure
The entity is a Jakarta Persistence entity mapped to the "accounts" table with the following key attributes:
- **Identity**: Auto-generated ID, unique IBAN
- **Account Information**: User-specific account number, creation date
- **Financial**: Balance (initialized to zero)
- **Ownership**: Associated user (owner), cascading delete relationship
- **Security**: Protected balance modification through access control

## Creation Methods
### 1. Service-Based Creation (Recommended)
The preferred method for creating Account instances is through the : `AccountService`
```java
// Create account for existing user
Account account = accountService.createAccount(userId);
```

This method:
- Validates the user exists and can own an account
- Handles concurrent account creation with pessimistic locking
- Automatically generates unique IBAN and account numbers
- Includes retry logic for handling conflicts
- Saves the account to the database transactionally

### 2. Factory Pattern (Internal Use)
For internal service operations, accounts can be created using the factory pattern:

```java
// Create account using factory (requires existing User object)
User user = userService.getUserById(userId);
Account account = Account.factory().createAccount(user);
// Note: Manual save required
accountRepository.save(account);
```

## Important Notes
- **Access Control**: The `setBalance()` method is protected and can only be called from authorized service classes
- **IBAN Generation**: IBANs are automatically generated using the user ID and account number
- **Zero Balance**: All new accounts start with a balance of zero
- **Cascade Delete**: Accounts are automatically deleted when the owner user is deleted
- **Unique Constraints**: Each account has a unique IBAN across the entire system
- **Retry Logic**: The creation process includes automatic retry handling for concurrent operations

## Best Practices
1. Always use `AccountService.createAccount()` for new account creation
2. Ensure the user exists and is validated before account creation (if not, You will get exception anyway. It's checked)
3. Handle potential exceptions during the creation process
4. Use transactional boundaries when creating accounts as part of larger operations
5. Never attempt to modify account balance directly - use `Transaction` instead

