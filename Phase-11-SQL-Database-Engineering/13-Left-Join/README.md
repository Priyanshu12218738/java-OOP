# LEFT JOIN

**Topic sequence:** SQL JOINs  
**Status:** <badge color="success">Covered — 2/2 correct</badge>  
**Source:** Updated Phase 5 PDF, pages 10–13.

## WHY LEFT JOIN?
Sometimes every row from the main (left) table must appear, even when there is no matching row in the right table. In the source example, Neha has department_id 105, which does not exist in Departments. We still need Neha in the result.

## Query
```sql
SELECT *
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.department_id;
```

## Result

| Employee | Department |
|---|---|
| Aman | QA |
| Rahul | Development |
| Priya | QA |
| Neha | NULL |

- All rows from the left table (Employees) are preserved.
- Matching department information is added where available.
- If no right-side match exists, right-side columns contain NULL.

## INNER JOIN vs LEFT JOIN

| INNER JOIN | LEFT JOIN |
|---|---|
| Only matching records | Every left-table record |
| Unmatched rows from either side excluded | Unmatched left rows included; right-side values NULL |

## Learner Check
1. Will Neha appear? — Yes.
2. What is Neha's department name? — NULL, because department_id 105 has no matching row.

Both answers and the explanation were accepted: **2/2**.

## Remember
LEFT JOIN preserves the left table. The table written immediately after FROM is the left side in this example.
