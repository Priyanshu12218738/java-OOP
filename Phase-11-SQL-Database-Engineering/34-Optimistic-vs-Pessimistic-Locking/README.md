# Lesson 34 — Optimistic vs Pessimistic Locking

**Status:** Concepts covered; practice questions pending  
**PDF coverage:** Pages 38–41 (continuation PDF lesson 35)

## 1. WHY — Why are two approaches needed?
The PDF uses an online shopping example. Product stock is 10:
- User A purchases 2 products.
- User B purchases 3 products.

The database must prevent incorrect stock values when users update the same product concurrently. The PDF introduces two approaches:
1. Optimistic Locking
2. Pessimistic Locking

## 2. WHAT — Optimistic Locking
Optimistic Locking assumes conflicts are rare. A transaction generally does not acquire a lock first. Instead, it checks at update time whether another transaction has already modified the data.

### Example — Version column
Initial product row:

| Product_ID | Stock | Version |
|---:|---:|---:|
| 101 | 10 | 1 |

Both User A and User B read version 1.

User A updates the stock from 10 to 8:

```sql
UPDATE products
SET stock = 8,
    version = version + 1
WHERE product_id = 101
  AND version = 1;
```

The update succeeds and the version becomes 2.

User B tries to update using the old version 1:

```sql
UPDATE products
SET stock = 7,
    version = version + 1
WHERE product_id = 101
  AND version = 1;
```

Zero rows are updated because the current version is 2. The conflict is detected; User B can read the latest data and retry or handle the failure.

**PDF shorthand:** Optimistic = Check before update.

## 3. WHAT — Pessimistic Locking
Pessimistic Locking assumes conflicts may occur. It acquires a lock before modifying data.

```sql
BEGIN;

SELECT *
FROM products
WHERE product_id = 101
FOR UPDATE;

UPDATE products
SET stock = stock - 2
WHERE product_id = 101;

COMMIT;
```

A second conflicting transaction must wait until the lock is released.

**PDF shorthand:** Pessimistic = Lock before update.

## 4. Comparison

| Optimistic Locking | Pessimistic Locking |
|---|---|
| Assumes conflicts are rare | Assumes conflicts may occur |
| Usually no upfront lock | Acquires a lock first |
| Commonly uses a version check | Commonly uses database locks |
| Conflict may require retry | Conflicting transaction may wait |
| Suitable for low-conflict workloads | Can suit high-conflict workloads |

## 5. Real-world usage listed in the PDF
- **Optimistic:** user profile editing, product information updates.
- **Pessimistic:** banking transactions, inventory updates with heavy contention.

The actual choice depends on workload and consistency requirements.

## 6. Practice questions — Pending
The PDF ends after asking:
1. What does Optimistic Locking assume?
2. When is the lock acquired in Pessimistic Locking?
3. What is the purpose of the version column in Optimistic Locking?
4. `SELECT ... FOR UPDATE` is an example of which approach?
5. If multiple users frequently update the same stock, which approach may be useful, and why?

The PDF does not include answers to these five questions. Keep practice pending until answered; the module's closing statement on page 41 does not replace this unanswered check.
