# GROUP BY

**Status:** <badge color="warning">Concept taught; practice not attempted</badge>  
**Source:** Updated Phase 5 PDF, pages 35–36.

## 1. WHY GROUP BY?
Suppose employees work in different departments and you need each department's total salary. Without GROUP BY, an aggregate such as SUM can calculate the overall total; GROUP BY divides rows into groups with the same value so you can calculate a result for each department.

## 2. Example Data

| Name | Department | Salary |
|---|---|---:|
| Aman | QA | 30000 |
| Rahul | Dev | 50000 |
| Priya | QA | 40000 |
| Neha | Dev | 60000 |
| Raj | HR | 35000 |

## 3. Query
```sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

Output:

| Department | Total Salary |
|---|---:|
| QA | 70000 |
| Dev | 110000 |
| HR | 35000 |

## 4. How GROUP BY works
1. SQL groups records by department.
2. Employees in the same department belong to the same group.
3. SUM(salary) adds salaries within each group.
4. One result row is returned per department group.

## 5. Practice Status
The PDF asked:
1. Purpose of GROUP BY.
2. Number of employees in QA.
3. HR department's total salary.
4. Which aggregate function calculates average salary?

The learner replied “next”, so the questions were skipped. No score recorded.
