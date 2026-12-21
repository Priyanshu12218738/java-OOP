# Lesson 30 — ACID Properties

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 24–27 (continuation PDF lesson 31)

## 1. WHY — Why ACID?
Bank transfer example: Account A has ₹5,000 and transfers ₹1,000 to Account B. Two operations are required:
1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.

If the deduction succeeds but the credit fails, money is removed without reaching the receiver. ACID properties help transactions remain reliable.

## 2. WHAT — ACID
ACID represents four important properties of database transactions.

| Letter | Property |
|---|---|
| A | Atomicity |
| C | Consistency |
| I | Isolation |
| D | Durability |

## 3. HOW — Four properties

### 1. Atomicity — All or Nothing
All transaction operations succeed, or the transaction is rolled back. If the debit succeeds but credit fails, the entire transfer is rolled back.

### 2. Consistency — Valid Data
A transaction must leave the database in a valid state. For example, a balance must not become negative if the business rules prohibit negative balances; database constraints must be respected.

### 3. Isolation — Transactions do not interfere incorrectly
Concurrent transactions are managed so that unwanted interference is prevented according to the selected isolation rules. Example: two users withdrawing from the same bank account.

### 4. Durability — Permanent Changes
After a transaction commits, its changes remain saved even if the system crashes or restarts.

## 4. PostgreSQL practical example

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

If an error occurs and the transaction must be undone:

```sql
ROLLBACK;
```

## 5. Quick revision

| Property | Meaning |
|---|---|
| Atomicity | All or Nothing |
| Consistency | Valid database state |
| Isolation | Transactions do not interfere incorrectly |
| Durability | Committed changes are permanent |

## 6. Practice answers (PDF page 27)
1. ACID = Atomicity, Consistency, Isolation, Durability.
2. Atomicity means All or Nothing: all operations succeed or the transaction rolls back.
3. Atomicity prevents partial changes from remaining after transaction failure.
4. Durability ensures committed data remains permanent.
5. Isolation manages interference among multiple transactions.

