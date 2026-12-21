# CTE — Common Table Expression

**Status:** <badge color="success">Completed — 4/4</badge>  
**Source:** Updated Phase 5 PDF, pages 26–29.

## 1. WHY CTE?
Nested subqueries can become difficult to read and maintain in larger SQL statements. A CTE lets you define a named query result and use it in the main statement, dividing a complex query into clearer parts.

## 2. What is a CTE?
CTE stands for **Common Table Expression**. It is a temporary named result set defined using `WITH` and available within the SQL statement.

```sql
WITH average_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT avg_salary
    FROM average_salary
);
```

## 3. How it works
Define the CTE:
```sql
WITH average_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
```
This calculates average salary and names the result `average_salary`.

Use the CTE in the main query:
```sql
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT avg_salary
    FROM average_salary
);
```

## 4. CTE vs Subquery

| Subquery | CTE |
|---|---|
| Query nested inside another query | Named result defined using WITH |
| Nested queries can become hard to read | Can make complex queries easier to read |
| Often used for a specific calculation | Can be referenced multiple times in the same statement |

CTE structure:
```sql
WITH cte_name AS (
    SELECT ...
)
SELECT *
FROM cte_name;
```
- `WITH` defines the CTE.
- `cte_name` names the temporary result.
- `AS` introduces the CTE query.
- The main query uses the CTE.

A normal CTE is not a permanently stored database table; its scope is the current SQL statement.

## 5. Practice and Evaluation
Using salaries Aman 30000, Rahul 50000, Priya 40000, Neha 60000, learner answered:
1. Full form — Common Table Expression. Correct.
2. Keyword — WITH. Correct.
3. If average is 45000 — Rahul and Neha. Correct.
4. Main benefit — divides query into smaller named parts for readability. Correct.

**Evaluation: 4/4.** Lesson marked completed.
