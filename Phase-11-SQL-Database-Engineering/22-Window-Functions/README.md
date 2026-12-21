# Window Functions

**Status:** <badge color="warning">Concept taught; practice skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 39–42.

## 1. WHY Window Functions?
Suppose you need each employee's salary and the average salary of that employee's department. GROUP BY would collapse each department into one row, losing the individual employee rows. Window functions calculate across related rows while keeping each row visible.

## 2. What are Window Functions?
Window functions perform calculations across related rows while retaining individual rows in the result.

Example data:

| Name | Department | Salary |
|---|---|---:|
| Aman | QA | 30000 |
| Priya | QA | 40000 |
| Rahul | Dev | 50000 |
| Neha | Dev | 60000 |
| Raj | HR | 35000 |

Query:
```sql
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS department_avg
FROM employees;
```

Output:

| Name | Department | Salary | Department Avg |
|---|---|---:|---:|
| Aman | QA | 30000 | 35000 |
| Priya | QA | 40000 | 35000 |
| Rahul | Dev | 50000 | 55000 |
| Neha | Dev | 60000 | 55000 |
| Raj | HR | 35000 | 35000 |

All five employee rows remain visible.

## 3. Understand the Syntax
```sql
AVG(salary) OVER (
    PARTITION BY department
)
```
- `AVG(salary)` calculates the average salary.
- `OVER()` defines the window calculation.
- `PARTITION BY department` calculates separately for each department without collapsing individual rows.

## 4. Important Window Functions

| Function | Purpose |
|---|---|
| ROW_NUMBER() | Assigns a unique sequential row number |
| RANK() | Ranks values; ties can leave gaps |
| DENSE_RANK() | Ranks values; ties do not leave gaps |
| SUM() OVER() | Calculates a window/partition total; can be used for running totals with ordering/frame |
| AVG() OVER() | Calculates a window/partition average |
| LAG() | Reads a previous row's value |
| LEAD() | Reads a next row's value |

Example ranking:
```sql
SELECT
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```
This ranks employees from highest salary downward.

## 5. Practice Status
The PDF asked about the purpose of window functions, PARTITION BY, ROW_NUMBER, RANK vs DENSE_RANK, and GROUP BY vs window functions. The learner replied “Next”, so practice was skipped. No score recorded.
