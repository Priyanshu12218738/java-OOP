# Aggregate Functions

**Status:** <badge color="warning">Concept taught; practice skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 32–35.

## 1. WHY Aggregate Functions?
With a large employee table, manually counting employees or calculating total, average, highest, and lowest salary is impractical. Aggregate functions calculate summary values from multiple rows.

## 2. What are Aggregate Functions?
Aggregate functions perform calculations on multiple rows and return a single result per group.

| Function | Purpose |
|---|---|
| `COUNT()` | Counts rows/values |
| `SUM()` | Calculates total |
| `AVG()` | Calculates average |
| `MAX()` | Finds maximum |
| `MIN()` | Finds minimum |

## 3. Example Data

| Name | Salary |
|---|---:|
| Aman | 30000 |
| Rahul | 50000 |
| Priya | 40000 |
| Neha | 60000 |

Count employees:
```sql
SELECT COUNT(*)
FROM employees;
-- 4
```

Total salary:
```sql
SELECT SUM(salary)
FROM employees;
-- 180000
```

Average salary:
```sql
SELECT AVG(salary)
FROM employees;
-- 45000
```

Highest salary:
```sql
SELECT MAX(salary)
FROM employees;
-- 60000
```

Lowest salary:
```sql
SELECT MIN(salary)
FROM employees;
-- 30000
```

## 4. Practice Status
The PDF asked about COUNT purpose, AVG, MAX, SUM, and the difference between COUNT(*) and COUNT(salary). The learner replied “idk next”. The source then gave a quick revision of COUNT, SUM, AVG, MAX, MIN and moved to GROUP BY.

No practice score was recorded; the concept was introduced but the exercise was skipped.
