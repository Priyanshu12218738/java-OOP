# Lesson 11 — SQL JOIN Foundations

**Status:** <badge color="success">Concept and basic practice covered</badge>  
**Source:** Updated Phase 5 PDF, pages 4–8.

## 1. WHY do we need JOIN?
Related information is often stored in separate tables. For example:
- Employees table stores employee name and department_id.
- Departments table stores department_id and department_name.

The employee name and department name cannot both be retrieved from Employees alone if department names exist only in Departments. JOIN combines related rows into one result.

## 2. Example Tables

**Employees**

| id | name | department_id |
|---:|---|---:|
| 1 | Aman | 101 |
| 2 | Rahul | 102 |
| 3 | Priya | 101 |

**Departments**

| department_id | department_name |
|---:|---|
| 101 | QA |
| 102 | Development |
| 103 | HR |

The common department_id connects the tables.

## 3. Basic JOIN Query
```sql
SELECT
    employees.name,
    departments.department_name
FROM employees
JOIN departments
ON employees.department_id = departments.department_id;
```

- `JOIN departments` adds the related table.
- `ON` defines the matching condition.
- The matching key is `employees.department_id = departments.department_id`.

In this basic example, `JOIN` without a qualifier means INNER JOIN.

## 4. Practice and Evaluation
Learner answers:
- Aman → QA.
- Rahul → Development.
- Priya → QA.
- Department ID 103 → no employee matches it.

All four answers were accepted (4/4). The explanation clarified that an unmatched HR department will not appear in an INNER JOIN because only matching records are returned.

A subsequent row-count check was initially answered as 2. Correction: the INNER JOIN returns **3 rows**, because all three employee rows have a matching department. Department 103 has no employee and is excluded.

## Learning Outcome
A JOIN combines related table data using a matching condition. Row counts depend on matching rows, not merely the number of distinct key values.

The next pages cover INNER, LEFT, RIGHT, FULL OUTER and SELF JOIN in detail.
