# Lesson 5 — Foreign Key

<badge>Complete</badge>

## Objective
Understand references between tables, parent/child relationships, and foreign-key validation.

## Source-Based Coverage
A Foreign Key is a column or column combination that references a key in another table. In the example, Departments.department_id is the parent key and Employees.department_id is the foreign key. It prevents an employee from referring to a department that does not exist.

## Practice and Progress
Foreign-key values may repeat and may be NULL unless NOT NULL is also specified. A table can have multiple foreign keys and can reference itself (for example, manager_id referencing employees.employee_id). Not every table must have a foreign key. Recorded evaluation: Lesson 5 cleared.

## Status
Complete — based on the learning record in the supplied PDF. Keep this page updated as the lesson is continued.
