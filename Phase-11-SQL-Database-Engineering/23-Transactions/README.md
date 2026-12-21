# SQL Transactions

**Status:** <badge color="warning">Concept taught; practice skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 42–45.

## 1. WHY Transactions?
Consider a bank transfer of ₹2,000 from Aman's account to Rahul's:
1. Deduct ₹2,000 from Aman.
2. Add ₹2,000 to Rahul.

If the first operation succeeds but the second fails, money is deducted without being credited. A transaction groups both operations so they are handled as one logical unit.

## 2. What is a Transaction?
A transaction is a group of database operations treated as one logical unit of work.

## 3. Important Transaction Commands

| Command | Purpose |
|---|---|
| BEGIN | Starts a transaction |
| COMMIT | Saves the transaction's changes |
| ROLLBACK | Undoes uncommitted changes |

## 4. Bank Transfer Example
```sql
BEGIN;

UPDATE accounts
SET balance = balance - 2000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 2000
WHERE account_id = 102;

COMMIT;
```

Both updates are committed together when successful.

## 5. What if an error occurs?
If the second UPDATE fails before the transaction is committed, execute:
```sql
ROLLBACK;
```
This undoes the transaction's uncommitted changes, including the earlier deduction.

## 6. Real-World Uses
- Banking applications.
- Payment gateways.
- E-commerce orders.
- Ticket booking systems.
- Inventory management.

## 7. Practice Status
The PDF asked:
1. What is an SQL transaction?
2. What does COMMIT do?
3. What does ROLLBACK do?
4. If money is deducted from Aman but not credited to Rahul, which command should be used: COMMIT, ROLLBACK, or DROP?
5. Which command starts a transaction?

The learner replied “Idk next”. The source explicitly skipped the practice and moved to Database Engineering. No score recorded; transaction topic is not marked complete.
