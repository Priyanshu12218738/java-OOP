# Lesson 10 — DQL (Data Query Language)

**Status:** <badge color="success">Complete — 5/5</badge>  
**Source:** Updated Phase 5 PDF, pages 1–4.

## 1. WHY DQL?
Suppose the employee table contains 1,000 employees. You need only employee names and salaries, and only for employees earning more than ₹40,000. You are not changing data; you only need to read it. DQL serves this purpose.

## 2. What is DQL?
DQL stands for **Data Query Language**. Its main purpose is retrieving data from a database. The main command is `SELECT`.

Retrieve every column and row:
```sql
SELECT *
FROM employee;
```
- `SELECT` retrieves data.
- `*` means all columns.
- `FROM employee` identifies the source table.

Retrieve selected columns:
```sql
SELECT name, salary
FROM employee;
```

Filter the result:
```sql
SELECT name, salary
FROM employee
WHERE salary > 40000;
```

## 3. SELECT vs UPDATE
```sql
-- Read/retrieve; does not modify table data
SELECT * FROM employee;

-- Modify existing records
UPDATE employee
SET salary = 50000
WHERE id = 110;
```

| SELECT | UPDATE |
|---|---|
| Reads/retrieves existing data | Modifies existing data |
| Does not change stored values | Changes stored values |

## 4. Practice and Evaluation
The learner submitted all five answers together:
1. DQL full form and purpose — Data Query Language; retrieve information from database.
2. Retrieve all columns and records — `SELECT * FROM employee;`
3. Retrieve name and age — `SELECT name, age FROM employee;`
4. Retrieve name and salary where salary > 30000 — `SELECT name, salary FROM employee WHERE salary > 30000;`
5. SELECT vs UPDATE — SELECT retrieves; UPDATE changes data.

**Evaluation: 5/5 correct.** All SQL statements and explanations were accepted. Lesson 10 was marked completed.

## Learning Outcome
Use SELECT to retrieve all or selected columns and apply WHERE to filter rows without modifying stored data.
