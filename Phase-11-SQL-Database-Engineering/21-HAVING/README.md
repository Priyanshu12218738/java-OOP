# HAVING

**Status:** <badge color="warning">Concept taught; practice skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 36–39.

## 1. WHY HAVING?
After calculating total salary per department with GROUP BY, you may need to show only departments whose total salary exceeds ₹70,000. HAVING filters the groups produced by GROUP BY.

## 2. What is HAVING?
HAVING is used to filter groups created by GROUP BY.

Using the same data:

| Name | Department | Salary |
|---|---|---:|
| Aman | QA | 30000 |
| Rahul | Dev | 50000 |
| Priya | QA | 40000 |
| Neha | Dev | 60000 |
| Raj | HR | 35000 |

Query:
```sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 70000;
```

Result:

| Department | Total Salary |
|---|---:|
| Dev | 110000 |

Why?
- QA = 70,000 → excluded because the condition is strictly greater than 70,000.
- Dev = 110,000 → included.
- HR = 35,000 → excluded.

## 3. WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Usually used before GROUP BY | Usually used after GROUP BY |
| Filters row-level conditions | Commonly filters aggregate results |

Example:
```sql
SELECT department, AVG(salary)
FROM employees
WHERE salary > 30000
GROUP BY department
HAVING AVG(salary) > 40000;
```

Conceptual sequence:
1. WHERE filters employees with salary above 30,000.
2. GROUP BY groups the remaining rows by department.
3. HAVING keeps groups whose average salary exceeds 40,000.

## 4. Practice Status
The PDF asked about HAVING purpose, whether QA's total of 70,000 satisfies `HAVING SUM(salary) > 70000`, WHERE vs HAVING, and a query for departments with average salary above 40,000.

The learner replied “next”; the practice was skipped. No score recorded.
