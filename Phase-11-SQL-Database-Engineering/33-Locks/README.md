# Lesson 33 — Locks

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 34–38 (continuation PDF lesson 34)

## 1. WHY — Why are locks needed?
Imagine a bank account with ₹5,000. Two users attempt to withdraw ₹1,000 and ₹2,000 concurrently. Without coordination, conflicting updates can cause problems such as an incorrect balance or lost update.

Database locks help control concurrent access.

## 2. WHAT — Lock
A **Lock** is a mechanism that controls concurrent transaction access to database resources such as rows or tables.

For example, while one transaction updates a row, another transaction may have to wait before performing a conflicting operation.

## 3. HOW — PostgreSQL lock examples

### 1. Shared row lock — FOR SHARE
Multiple transactions can hold shared locks on a row. Conflicting updates/deletes may be blocked.

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 1
FOR SHARE;

COMMIT;
```

### 2. Row lock — FOR UPDATE
Locks selected rows for an update workflow. Conflicting transactions may need to wait.

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1;

COMMIT;
```

### 3. Table lock
Acquire a specified lock mode on the entire table:

```sql
LOCK TABLE accounts IN ACCESS EXCLUSIVE MODE;
```

This is a strong table lock and can block other operations.

## 4. Important lock types in the PDF

| Lock | Purpose |
|---|---|
| FOR SHARE | Shared row lock |
| FOR UPDATE | Row-level lock for an update workflow |
| Table Lock | Controls table-level operations |
| ACCESS EXCLUSIVE | Strong table-level lock; blocks conflicting access |

**Important distinction:** FOR UPDATE is a row-level lock; ACCESS EXCLUSIVE is a table-level lock mode.

## 5. Locks vs Deadlocks

| Locks | Deadlocks |
|---|---|
| Control concurrent access | Circular waiting situation |
| Normal database mechanism | Problem situation |
| Help maintain data consistency | May cause a transaction to be aborted |

## 6. Practice answers (PDF page 38)
1. A lock controls concurrent transaction access to database resources.
2. SELECT ... FOR UPDATE acquires row-level locks on selected rows so conflicting transactions cannot modify them at the same time.
3. Multiple transactions can acquire shared locks on the same row and read it; conflicting updates/deletes may be blocked.
4. Row-level lock applies to specific rows; table-level lock applies to the table.
5. Yes. Locks coordinate conflicting operations and help control concurrent access.

