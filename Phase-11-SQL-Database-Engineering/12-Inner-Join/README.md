# INNER JOIN

**Topic sequence:** SQL JOINs  
**Status:** <badge color="success">Covered — row-count check corrected</badge>  
**Source:** Updated Phase 5 PDF, pages 8–10.

## Meaning
INNER JOIN returns only rows for which the join condition matches in both tables.

```sql
SELECT *
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

Using the source data:

**Employees:** Aman (101), Rahul (102), Priya (101), Neha (105).  
**Departments:** 101 = QA, 102 = Development, 103 = HR.

Result:

| Employee | Department |
|---|---|
| Aman | QA |
| Rahul | Development |
| Priya | QA |

Neha is excluded because department 105 does not exist in Departments. HR is excluded because no employee matches department 103.

## Row-count Practice
The learner first answered 2 rows. Correction: **3 rows**, because Aman, Rahul, and Priya each match a department. On adding Neha with department_id 105 and no matching department, the learner correctly answered that the result remains **3 rows**.

## Interview Rule
**INNER JOIN = only matching records.**

Question raised in the PDF: if all employees must appear even when no department matches, use LEFT JOIN. That is the next topic.
