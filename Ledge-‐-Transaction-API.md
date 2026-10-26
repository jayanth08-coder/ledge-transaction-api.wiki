Welcome to the Transaction_Ledger wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Ledge — Transaction Ledger API</span></h1><h2><span>Overview</span></h2><p><strong><span>Ledge</span></strong><span> is a backend API for managing financial accounts and recording credit and debit transactions, with a focus on data integrity, atomic operations, duplicate prevention, and reliable balance management.</span></p><p><span>The system supports:</span></p><ul><li><p><span>Account creation with a zero initial balance.</span></p></li><li><p><span>Credit and debit transactions.</span></p></li><li><p><span>Duplicate transaction prevention.</span></p></li><li><p><span>Account balance retrieval.</span></p></li><li><p><span>Transaction history with filtering, pagination, and sorting.</span></p></li><li><p><span>Atomic database operations.</span></p></li><li><p><span>Consistent validation and error handling.</span></p></li><li><p><span>Immutable transaction records.</span></p></li></ul><h3><span>Technology Stack</span></h3>
Component | Technology
-- | --
Backend | Python + FastAPI
Database | PostgreSQL
ORM | SQLAlchemy
Validation | Pydantic
Migrations | Alembic
Testing | Pytest
API Documentation | OpenAPI / Swagger UI

<h2><span>Architecture</span></h2><pre><code><span>                 Client / API Consumer
                          |
                          v
                   FastAPI Application
                          |
                          v
                      API Routes
                          |
                          v
                   Request Validation
                       Pydantic
                          |
                          v
                     Ledge Service
                    Business Logic
                          |
                          v
                    SQLAlchemy ORM
                          |
                          v
                      PostgreSQL
                 /        |        \
                v         v         v
            Accounts  Transactions  Constraints</span></code></pre><h3><span>Core Principles</span></h3><ol start="1"><li><p><strong><span>Data integrity:</span></strong><span> Prevent inconsistent account balances.</span></p></li><li><p><strong><span>Atomicity:</span></strong><span> Related database changes succeed or fail together.</span></p></li><li><p><strong><span>Duplicate protection:</span></strong><span> Prevent the same logical transaction from being applied twice.</span></p></li><li><p><strong><span>Immutability:</span></strong><span> Preserve transaction history.</span></p></li><li><p><strong><span>Maintainability:</span></strong><span> Separate API routes, business logic, and database operations.</span></p></li><li><p><strong><span>Reliability:</span></strong><span> Validate inputs and handle failures consistently.</span></p></li><li><p><strong><span>Testability:</span></strong><span> Verify normal operations, edge cases, and concurrent requests.</span></p></li></ol><h2><span>Core API Workflows</span></h2><h3><span>1. Create Account</span></h3><p><code><span>POST /accounts</span></code></p><pre><code><span>Request
   |
   v
Validate Account Name
   |
   v
Generate Account ID and Timestamp
   |
   v
Initialize Balance to Zero
   |
   v
Save Account
   |
   v
Return Account Details</span></code></pre><p><span>The client cannot set the initial balance.</span></p><h3><span>2. Create Transaction</span></h3><p><code><span>POST /accounts/{account_id}/transactions</span></code></p><pre><code><span>Receive Request
      |
      v
Validate Input
      |
      v
Begin Database Transaction
      |
      v
Lock Account Row
      |
      v
Check Account and Duplicate Reference
      |
      v
Validate Transaction Rules
      |
      v
Check Sufficient Balance for Debit
      |
      v
Insert Transaction Record
      |
      v
Update Account Balance
      |
      v
Commit Database Transaction
      |
      v
Return Response</span></code></pre><p><span>If an operation fails, the database transaction must roll back without leaving partial changes.</span></p><h3><span>3. Prevent Duplicate Transactions</span></h3><p><span>The database enforces uniqueness on:</span></p><pre><code><span>UNIQUE (account_id, reference_id)</span></code></pre><p><span>If a reference ID is reused for the same account, the API rejects the duplicate and leaves the balance unchanged.</span></p><p><span>The same reference ID may be used by another account.</span></p><h3><span>4. Retrieve Account Balance</span></h3><p><code><span>GET /accounts/{account_id}/balance</span></code></p><p><span>The API verifies that the account exists and returns its current balance.</span></p><h3><span>5. Retrieve Transaction History</span></h3><p><code><span>GET /accounts/{account_id}/transactions</span></code></p><p><span>Supported query parameters:</span></p><ul><li><p><code><span>type</span></code><span>: Filter by </span><code><span>credit</span></code><span> or </span><code><span>debit</span></code><span>.</span></p></li><li><p><code><span>page</span></code><span>: Page number, starting at 1.</span></p></li><li><p><code><span>limit</span></code><span>: Maximum number of records per page.</span></p></li></ul><p><span>Transactions are returned in latest-first order, with pagination metadata.</span></p><h2><span>Data Integrity</span></h2><p><span>Ledge is designed to maintain consistency between account balances and transaction records.</span></p><ul><li><p><span>Monetary values use decimal arithmetic.</span></p></li><li><p><span>Transaction amounts must be positive.</span></p></li><li><p><span>Transaction types must be valid.</span></p></li><li><p><span>Debit transactions cannot exceed the available balance.</span></p></li><li><p><span>Duplicate references are prevented through database constraints.</span></p></li><li><p><span>Transaction creation and balance updates are atomic.</span></p></li><li><p><span>Transaction records cannot be edited or deleted through the API.</span></p></li></ul><h2><span>Testing Strategy</span></h2><p><span>The implementation should include tests for:</span></p><ul><li><p><span>Account creation and validation.</span></p></li><li><p><span>Credit and debit operations.</span></p></li><li><p><span>Insufficient funds.</span></p></li><li><p><span>Duplicate transactions.</span></p></li><li><p><span>Transaction history filtering and pagination.</span></p></li><li><p><span>Invalid requests and missing accounts.</span></p></li><li><p><span>Database rollback on failure.</span></p></li><li><p><span>Concurrent debit requests.</span></p></li><li><p><span>Transaction immutability through the API.</span></p></li></ul><h2><span>Optional Enhancements</span></h2><p><span>After completing the required assessment functionality, potential improvements include:</span></p><ul><li><p><span>Balance reconciliation.</span></p></li><li><p><span>Request-level idempotency keys.</span></p></li><li><p><span>Atomic transfers between accounts.</span></p></li><li><p><span>Docker-based local setup.</span></p></li></ul><p><span>These enhancements should only be documented as implemented after they have been completed and tested.</span></p><h2><span>Goal</span></h2><p><span>Ledge aims to demonstrate that a well-designed backend is more than a collection of CRUD endpoints. It must preserve data integrity, handle failures predictably, and remain reliable under concurrent operations.</span></p></body></html><!--EndFragment-->
</body>
</html>