# Lesson 32 — Deadlocks

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 31–34 (continuation PDF lesson 33)

## 1. WHY — Why understand deadlocks?
The PDF's banking example:
- Transaction A locks Account 1.
- Transaction B locks Account 2.
- A now needs Account 2.
- B now needs Account 1.

Both transactions wait for a resource held by the other. Neither can proceed.

## 2. WHAT — Deadlock
A **Deadlock** is a situation in which two or more transactions wait for one another's locked resources and cannot proceed.

The page 32 diagram illustrates the circular wait: A holds Lock 1 and waits for Lock 2; B holds Lock 2 and waits for Lock 1.

## 3. HOW — Practical SQL example

**Transaction A**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 2;

COMMIT;
```

**Transaction B**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 300
WHERE account_id = 2;

UPDATE accounts
SET balance = balance + 300
WHERE account_id = 1;

COMMIT;
```

If both transactions lock rows in opposite orders, a deadlock can occur. PostgreSQL detects a deadlock and generally aborts one transaction so the other can proceed.

## 4. Prevention and handling
1. **Consistent Lock Ordering:** access/update records in the same order, e.g. Account 1 before Account 2.
2. **Keep Transactions Short:** do not keep transactions open unnecessarily.
3. **Retry Failed Transactions:** the application can safely retry the transaction that failed because of the deadlock.

## 5. Interview quick revision

| Question | Answer |
|---|---|
| What is a deadlock? | Transactions waiting for each other's locks |
| What does PostgreSQL do? | Detects it and aborts one transaction |
| Prevention? | Consistent lock ordering |
| Error handling? | Safely retry the transaction |

## 6. Practice answers (PDF page 34)
1. Two or more transactions wait for each other's locked resources and cannot proceed.
2. Each transaction holds a lock needed by the other.
3. A deadlock can occur.
4. PostgreSQL generally aborts one transaction so the other can proceed.
5. Use consistent lock ordering: acquire/update records in the same order.

