# Subqueries

**Topic sequence:** SQL querying  
**Status:** <badge color="warning">Concept taught; practice skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 23–26.

## 1. WHY do we need Subqueries?
Suppose you need employees whose salary is greater than the company's average salary. First calculate the average, then compare each employee's salary against it. A subquery lets both operations be expressed in one SQL statement.

## 2. What is a Subquery?
A subquery is a query inside another query.

```sql
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

## 3. Execution idea
1. Inner query: `SELECT AVG(salary) FROM employees;`
2. Suppose it returns ₹40,000.
3. Outer query finds employees whose salary is greater than 40,000.

Conceptual outer query after the inner result:
```sql
SELECT name, salary
FROM employees
WHERE salary > 40000;
```

## 4. Another Example — Employees in QA
```sql
SELECT name
FROM employees
WHERE department_id = (
    SELECT department_id
    FROM departments
    WHERE department_name = 'QA'
);
```
The inner query finds QA's department ID; the outer query finds employees in that department. This scalar-subquery example assumes the department name resolves to one department ID.

## 5. Practice Status
Source data:

| id | name | salary |
|---:|---|---:|
| 1 | Aman | 30000 |
| 2 | Rahul | 50000 |
| 3 | Priya | 40000 |
| 4 | Neha | 60000 |

Questions asked: calculate average salary; identify employees above average; define subquery; identify which query is evaluated as the inner query in the example.

The learner replied “idk next”; the questions were skipped. No score was recorded.

## Learning Outcome
A subquery nests one SQL query inside another and can provide a calculated value or set used by the outer query.
