## Overview
The entity represents a regular bank user containing personal information and account relationships. This guide explains how to programmatically create User instances within the banking application backend. `User`
## Entity Structure
The entity extends and implements and interfaces. It's a Jakarta Persistence entity mapped to the "users" table with the following key attributes:
- **Identity**: Auto-generated ID, unique username
- **Personal Information**: First name, last name, PESEL (Polish national ID) (unique), date of birth
- **Contact Details**: Email address (unique), phone number (unique)
- **Security**: Password, roles, account status flags
- **Banking**: Associated accounts, account counter

## Creation Methods
### 1. Builder Pattern (Recommended)
The preferred method for creating User instances is using the step builder pattern:

```java
User user = User.builder()
    .withFirstname("John")
    .withLastname("Doe")
    .withPesel("90010112345")
    .withDateOfBirth(LocalDate.of(1990, 1, 1))
    .withEmail("john.doe@example.com")
    .withPhoneNumber("123456789")
    .withPassword("SecurePassword123!")
    .build();
```

### 2. For testing purposes, use the : `TestUserBuilder`
```
// Random test user
User testUser = TestUserBuilder.createRandomTestUser();

// Predefined test user
User testUser = TestUserBuilder.createTestUser();

// Integration test user
User testUser = TestUserBuilder.createRandomTestUserForIntegrationTests();
```