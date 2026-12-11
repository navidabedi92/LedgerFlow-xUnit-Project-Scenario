# LedgerFlow — Financial Transaction Processing System

**Level:** Intermediate → Advanced  
**Target platform:** .NET 8  
**Testing framework:** xUnit  
**Purpose:** Learn xUnit through a realistic, database-heavy backend project.

---

## 1. Project overview

Build a backend system for a financial company. Customers have multiple accounts and can transfer money, schedule transactions, exchange currencies, receive payments, and view transaction history.

The system must guarantee financial consistency, prevent duplicate transactions, handle concurrent requests, and recover from failures.

**Core challenge:** A transaction must never result in money disappearing, being duplicated, or being incorrectly credited—even when requests arrive simultaneously or external services fail.

## 2. Business requirements

### A. Customer and account management

Each customer can have multiple accounts.

Account properties:

- Account number
- Customer ID
- Currency
- Current balance
- Available balance
- Account status
- Daily transaction limit
- Creation date

Business rules:

1. A customer can have multiple accounts.
2. An account can be Active, Frozen, Closed, or Suspended.
3. Frozen accounts cannot initiate transactions.
4. Closed accounts cannot send or receive money.
5. Every account must have a unique account number.
6. An account cannot have a negative available balance.
7. Some account types permit overdrafts within a predefined limit.

### B. Money transfer

Customers can transfer money between accounts.

A transfer request contains:

- Source account
- Destination account
- Amount
- Currency
- Description
- Request ID (idempotency key)

Business rules:

1. Source and destination accounts must exist.
2. Both accounts must be eligible for the transaction.
3. The amount must be greater than zero.
4. The source account must have sufficient available funds.
5. The transaction must respect daily limits.
6. The source account must be debited exactly once.
7. The destination account must be credited exactly once.
8. Both operations must succeed or neither should take effect.
9. Duplicate requests must not create duplicate transfers.
10. A transfer between two accounts belonging to the same customer is allowed.
11. A transfer to the same account is prohibited.

### C. Currency exchange

Customers can transfer money between accounts with different currencies. The system retrieves exchange rates from an external provider.

Business rules:

1. Exchange rates have an expiration time.
2. The system must not use expired rates.
3. The customer must see the exchange rate before confirming.
4. The exchange rate must remain fixed once the transaction is accepted.
5. Exchange fees depend on the customer's account type.
6. Rounding must follow the configured currency precision.
7. If the exchange provider is unavailable, the system must follow a defined fallback policy.
8. The transaction must be atomic.

### D. Scheduled transfers

Customers can schedule transfers for a future date.

Business rules:

1. The scheduled date cannot be in the past.
2. A scheduled transfer must be executed only once.
3. Insufficient funds must result in a failed scheduled transfer.
4. Failed transfers must be recorded with a reason.
5. Customers can cancel pending scheduled transfers.
6. Customers cannot cancel already completed transfers.
7. Multiple scheduled transfers must respect account balance and daily limits.
8. Time zones and daylight-saving transitions must be handled correctly.

### E. Transaction history and reporting

Customers can retrieve transaction history.

Features:

- Pagination
- Date filtering
- Transaction type filtering
- Currency filtering
- Sorting
- Export to CSV

Business rules:

1. Customers can only access their own transactions.
2. Pagination must not produce duplicate records.
3. Filtering must work correctly with combined conditions.
4. Transaction history must reflect completed transactions accurately.
5. Failed and reversed transactions must have distinguishable statuses.

---

# 3. Testing assignment

Do not simply test whether methods return expected values. Investigate system behavior under normal, invalid, concurrent, and failure conditions.

## Level 1 — Fundamental xUnit features

| ID | Test scenario | Expected behavior |
|---|---|---|
| T01 | Transfer with valid accounts and sufficient funds | Transfer succeeds |
| T02 | Transfer with zero amount | Rejected |
| T03 | Transfer with negative amount | Rejected |
| T04 | Transfer with insufficient balance | Rejected |
| T05 | Transfer to a nonexistent account | Rejected |
| T06 | Transfer from a frozen account | Rejected |
| T07 | Transfer to a closed account | Rejected |
| T08 | Transfer to the same account | Rejected |
| T09 | Transfer with maximum permitted amount | Accepted |
| T10 | Transfer exceeding daily limit | Rejected |

**xUnit features to practice:**

- `[Fact]`
- `[Theory]`
- `[InlineData]`
- Assertions
- Exception assertions
- Test naming conventions

## Level 2 — Advanced test data and organization

| ID | Test scenario | Expected behavior |
|---|---|---|
| T11 | Transfers with multiple currencies | Correct currency rules applied |
| T12 | Different account types | Correct account-specific limits applied |
| T13 | Multiple customer configurations | Customer-specific rules respected |
| T14 | Different exchange rates | Correct converted amount |
| T15 | Multiple transaction fee configurations | Correct fee calculated |
| T16 | Currencies with different decimal precision | Correct rounding |
| T17 | Large transaction amounts | No overflow or precision errors |
| T18 | Combinations of account status and transaction type | Only permitted combinations succeed |

**xUnit features to practice:**

- `[MemberData]`
- `[ClassData]`
- Custom data attributes
- Theory data classes
- Custom test collections
- Shared test context

## Level 3 — Dependency isolation and mocking

Dependencies include:

- Exchange rate provider
- Notification service
- Account repository
- Transaction repository
- Audit service
- Background job scheduler

| ID | Test scenario | Expected behavior |
|---|---|---|
| T19 | Exchange provider returns a valid rate | Transfer uses that rate |
| T20 | Exchange provider times out | Defined fallback/error policy applied |
| T21 | Exchange provider returns expired rate | Expired rate rejected |
| T22 | Notification service fails after successful transfer | Transfer remains successful |
| T23 | Database operation fails during transfer | Transaction rolled back |
| T24 | Audit service fails | Defined audit failure policy enforced |
| T25 | Repository returns no account | Correct business error returned |
| T26 | External provider returns malformed response | Failure handled safely |

**xUnit features and techniques to practice:**

- Constructor-based setup
- `IClassFixture<T>`
- `ICollectionFixture<T>`
- `IDisposable`
- `IAsyncLifetime`
- Asynchronous tests
- Test isolation

Use a mocking library such as Moq to isolate dependencies. Verify that important dependencies are called with the correct arguments.

## Level 4 — Database integration testing

Use a real SQL Server test database.

| ID | Test scenario | Expected behavior |
|---|---|---|
| T27 | Create and retrieve an account | Persisted data matches |
| T28 | Execute a transfer | Both account balances updated |
| T29 | Database failure during debit | No partial transaction |
| T30 | Database failure during credit | Debit is rolled back |
| T31 | Unique account number constraint | Duplicate rejected |
| T32 | Transaction history after multiple transfers | Correct records returned |
| T33 | Execute multiple transactions in sequence | Balances remain consistent |
| T34 | Database connection lost during transaction | Failure handled without inconsistent state |
| T35 | Rollback after an exception | Database remains consistent |

**Techniques to practice:**

- Async test lifecycle
- Database fixture management
- Shared test infrastructure
- Transaction isolation
- Test cleanup
- Real database integration
- Test execution against a fresh database

## Level 5 — Concurrency and race conditions

Example: an account has €100. Two requests arrive simultaneously:

- Request A tries to transfer €80.
- Request B tries to transfer €70.

Both requests initially see €100. Without concurrency protection, both might succeed and create an invalid balance.

| ID | Test scenario | Expected behavior |
|---|---|---|
| T36 | Two simultaneous transfers from one account | No overdraft |
| T37 | Multiple simultaneous transfers to one account | All successful credits accounted for |
| T38 | Same idempotency key used simultaneously | Only one transaction executed |
| T39 | Two transactions update the same account | No lost updates |
| T40 | Simultaneous transactions exceed daily limit | Limit never exceeded |
| T41 | Deadlock occurs during concurrent transfers | Appropriate retry or failure behavior |
| T42 | Same scheduled job executes twice | Transfer occurs only once |

**xUnit features and techniques:**

- Async tests
- `Task.WhenAll`
- Controlled synchronization
- Parallel test execution
- Test collections
- Collection fixtures

Concurrency tests need deliberate synchronization. Simply launching many tasks does not guarantee that a race condition has been reproduced.

## Level 6 — Advanced xUnit capabilities

| Feature | Assignment |
|---|---|
| `IClassFixture<T>` | Share expensive database setup between tests in one class |
| `ICollectionFixture<T>` | Share a test database across related test classes |
| `IAsyncLifetime` | Initialize and clean up asynchronous resources |
| `TheoryData<T>` | Build strongly typed test datasets |
| Custom Fact attribute | Create a test attribute for a special test category |
| Trait | Categorize tests into Unit, Integration, and Slow |
| `ITestOutputHelper` | Log transaction details during test execution |
| `MemberData` | Generate complex transaction scenarios |
| Parallelization controls | Prevent conflicts between tests sharing resources |
| Conditional execution | Handle unavailable external test infrastructure |
| `Record.Exception` | Capture and inspect exceptions |
| `Assert.Collection` | Verify ordered transaction-history results |

---

# 4. Advanced business scenarios

These combine multiple business rules and dependencies.

## Scenario A — Partial failure during a transfer

A customer transfers €500.

1. Source account is debited.
2. Database connection fails before the destination is credited.
3. The application attempts to roll back.
4. The client retries the request.

**Your task:** Ensure that the final financial state is consistent and the customer is not charged twice.

## Scenario B — Exchange rate changes during a transaction

1. Customer requests an exchange.
2. The system obtains an exchange rate.
3. The provider publishes a new rate.
4. Customer confirms the original quote.

**Your task:** Ensure the accepted transaction uses the correct quoted rate and respects its expiration policy.

## Scenario C — Scheduled transfers compete for funds

An account has €1,000. Three scheduled transfers are due on the same day:

- €600
- €300
- €200

**Your task:** Ensure that execution order, insufficient funds, and retry behavior produce a deterministic and financially consistent outcome.

## Scenario D — Notification service outage

A transfer succeeds, but the notification provider is unavailable for 30 minutes.

**Your task:** Ensure the transfer is not repeated, notifications are eventually delivered, and failures can be retried safely.

## Scenario E — Duplicate requests after a network timeout

The server processes a transfer successfully, but the client never receives the response. The client sends the same request again.

**Your task:** Ensure the system returns the original transaction result instead of creating another transfer.

---

# 5. Suggested solution structure

Organize your work into separate test projects:

| Project | Responsibility |
|---|---|
| `LedgerFlow.UnitTests` | Business logic and validation |
| `LedgerFlow.IntegrationTests` | Database and repository behavior |
| `LedgerFlow.ApiTests` | HTTP endpoints and API contracts |
| `LedgerFlow.ConcurrencyTests` | Simultaneous operations and race conditions |

Use separate test categories so Jenkins can run fast tests on every commit and slower tests before release.

---

# 6. Learning roadmap

| Phase | Focus | Scenarios |
|---|---|---|
| 1 | xUnit fundamentals: Fact, Theory, InlineData, assertions, exceptions | T01–T10 |
| 2 | Test data and organization: MemberData, ClassData, fixtures, lifecycle | T11–T18 |
| 3 | Mocking and async: Moq, async tests, dependency verification | T19–T26 |
| 4 | Database integration: real database, transactions, fixtures, cleanup | T27–T35 |
| 5 | Concurrency: synchronization, parallel execution, race conditions | T36–T42 |
| 6 | Advanced scenarios: combined components and failure recovery | Scenarios A–E |

---

# 7. Definition of done

The project is complete when:

- Every critical business rule has automated tests.
- Invalid operations cannot modify account balances.
- Database failures cannot leave partial transfers.
- Duplicate requests cannot create duplicate transactions.
- Concurrent operations preserve financial consistency.
- Tests can run repeatedly without depending on previous test data.
- Integration tests use a real SQL Server instance.
- Unit tests do not require a database.
- Jenkins can execute the test suites independently.
- Test failures produce useful diagnostic information.

## Final challenge: mutation testing

Do not just make the tests pass. Deliberately introduce bugs into your implementation:

- Remove a balance check.
- Disable transaction rollback.
- Remove idempotency validation.
- Introduce a race condition.
- Change a currency rounding rule.
- Allow a frozen account to transfer money.

Your tests should detect these changes.

The objective is not to maximize the number of tests. It is to build a test suite that genuinely protects the system from production failures.
