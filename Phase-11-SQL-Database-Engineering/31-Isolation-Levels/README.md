# Lesson 31 — Isolation Levels

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 27–31 (continuation PDF lesson 32)

## 1. WHY — Why Isolation Levels?
Imagine a bank account has ₹5,000. Transaction A withdraws ₹1,000 while Transaction B reads the balance. The database must define when one transaction can observe another transaction's changes.

## 2. WHAT — Isolation Level
An **Isolation Level** defines how much concurrent transactions can access or observe one another's changes.

The PDF lists the four standard SQL isolation levels:

| Isolation level | Protection / strength described in the PDF |
|---|---|
| Read Uncommitted | Lowest isolation |
| Read Committed | Prevents dirty reads |
| Repeatable Read | Prevents non-repeatable reads |
| Serializable | Strongest isolation |

## 3. Important concurrency problems

### 1. Dirty Read
A transaction reads another transaction's uncommitted data.

Example:
- A changes a balance to ₹4,000 but has not committed.
- B reads ₹4,000.
- A rolls back.
- B read data that was never committed.

### 2. Non-Repeatable Read
A transaction reads the same row twice but receives different values.

Example:
- A reads balance ₹5,000.
- B changes it to ₹4,000 and commits.
- A reads the row again and sees ₹4,000.

### 3. Phantom Read
A transaction runs the same condition twice and gets a different set of rows.

Example:

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Another transaction inserts an employee with salary ₹60,000 and commits. When the first transaction repeats the query, the new row may appear.

## 4. PostgreSQL practical syntax

```sql
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM accounts;

COMMIT;
```

Other levels:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ COMMITTED;

BEGIN TRANSACTION
ISOLATION LEVEL REPEATABLE READ;

BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;
```

### PostgreSQL-specific points from the PDF
- PostgreSQL's Read Uncommitted behaves like Read Committed.
- Default isolation level: Read Committed.
- PostgreSQL Repeatable Read also prevents phantom reads.
- Serializable provides the strongest isolation. A serialization failure may require retrying the transaction.

## 5. Quick revision

| Problem | Meaning |
|---|---|
| Dirty Read | Uncommitted data is read |
| Non-Repeatable Read | Same row, different values |
| Phantom Read | Same query, different row set |

## 6. Practice answers (PDF page 31)
1. Isolation level defines how much concurrent transactions can access or observe each other's changes.
2. PostgreSQL default: Read Committed.
3. Dirty Read: reading another transaction's uncommitted data.
4. Non-Repeatable Read changes the value of the same row; Phantom Read changes the set of rows returned by the same query.
5. Serializable is PostgreSQL's strongest isolation level.

