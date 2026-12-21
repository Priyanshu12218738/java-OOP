# SELF JOIN

**Topic sequence:** SQL JOINs  
**Status:** <badge color="warning">Concept taught; practice questions skipped</badge>  
**Source:** Updated Phase 5 PDF, pages 19–23.

## 1. WHY SELF JOIN?
A company may store employees and their managers in the same Employees table. To show each employee alongside their manager, we join the table to itself using two aliases.

Example:

| employee_id | name | manager_id |
|---:|---|---:|
| 101 | Aman | 103 |
| 102 | Rahul | 103 |
| 103 | Priya | NULL |
| 104 | Neha | 101 |

- Aman reports to employee 103 (Priya).
- Rahul also reports to Priya.
- Neha reports to Aman.
- Priya has no manager.

## 2. Query
```sql
SELECT
    e.name AS employee_name,
    m.name AS manager_name
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.employee_id;
```

## 3. Understand the aliases and condition
- `e` represents the employee role.
- `m` represents the manager role.
- Both aliases refer to the same physical Employees table.
- `e.manager_id = m.employee_id` matches an employee's manager ID to another employee's ID.
- LEFT JOIN keeps Priya in the result even though she has no manager.

Expected output:

| Employee Name | Manager Name |
|---|---|
| Aman | Priya |
| Rahul | Priya |
| Priya | NULL |
| Neha | Aman |

## 4. Important Concept
SELF JOIN is **not a separate JOIN type**. It is a technique: joining a table with itself. The example uses LEFT JOIN, but self-joins can use other join types depending on the requirement.

Common use cases:
- Employee–Manager relationships.
- Category–Parent Category.
- Person–Referral Person.
- Hierarchical data.

## 5. Practice Status
The PDF listed these questions:
1. Aman ka manager kaun hai?
2. Neha ka manager kaun hai?
3. If LEFT JOIN is replaced with INNER JOIN, will Priya appear? Why?
4. What are aliases e and m for?

The learner replied “next”, so the practice questions were skipped. Do not record a practice score or mark the exercise as passed.

## Learning Outcome
Use aliases to represent two roles of the same table and match a self-referencing foreign key to the referenced row.
