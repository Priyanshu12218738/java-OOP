# RIGHT JOIN and FULL OUTER JOIN

**Topic sequence:** SQL JOINs  
**Status:** <badge color="success">Covered — row-count correction recorded</badge>  
**Source:** Updated Phase 5 PDF, pages 13–19.

## RIGHT JOIN
RIGHT JOIN preserves **all rows from the right-side table** and includes matching rows from the left table.

```sql
SELECT *
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.department_id;
```

Using the source tables:

**Employees:** Aman (101), Rahul (102), Priya (101), Neha (105).  
**Departments:** 101 = QA, 102 = Development, 103 = HR.

Result:

| Employee ID | Employee | Employee Dept ID | Department |
|---:|---|---:|---|
| 1 | Aman | 101 | QA |
| 3 | Priya | 101 | QA |
| 2 | Rahul | 102 | Development |
| NULL | NULL | NULL | HR |

There are **4 rows**, not 3:
- Department 101 matches two employees (Aman and Priya).
- Department 102 matches Rahul.
- Department 103 has no employee, but HR is retained by RIGHT JOIN.
- Neha is excluded because RIGHT JOIN preserves Departments, not all Employees.

The learner challenged the first row-count correction and was right: Rahul and Priya are separate matching employee rows. Correct result: 4 rows.

## FULL OUTER JOIN
FULL OUTER JOIN preserves all rows from both tables:
- Matching records are combined.
- An unmatched employee remains, with department columns NULL.
- An unmatched department remains, with employee columns NULL.

```sql
SELECT *
FROM employees
FULL OUTER JOIN departments
ON employees.department_id = departments.department_id;
```

Result:

| Employee ID | Employee | Employee Dept ID | Department |
|---:|---|---:|---|
| 1 | Aman | 101 | QA |
| 3 | Priya | 101 | QA |
| 2 | Rahul | 102 | Development |
| 4 | Neha | 105 | NULL |
| NULL | NULL | NULL | HR |

Total: **5 rows**.

## Four JOINs — Quick Revision

| JOIN | What it returns |
|---|---|
| INNER | Only matching records |
| LEFT | All left + matching right |
| RIGHT | All right + matching left |
| FULL OUTER | All records from both tables |

## Interview-Style Practice
Given 4 employee rows, 3 department rows, 3 matching employees, 1 unmatched employee and 1 unmatched department, the learner selected FULL OUTER JOIN and submitted:

```sql
SELECT *
FROM employee
FULL OUTER JOIN departments
ON employee.department_id = departments.department_id;
```

Accepted: **5/5**. Naming note: earlier examples used `employees`; use the actual table name consistently in your database.

## Important Distinction
RIGHT JOIN returns all right-side records; FULL OUTER JOIN returns all records from both sides, including both kinds of unmatched row.

*PostgreSQL supports FULL OUTER JOIN. Other database systems may differ in syntax/support.*
