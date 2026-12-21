# Views

**Status:** <badge color="success">Completed — concept and CREATE VIEW correct</badge>  
**Source:** Updated Phase 5 PDF, pages 30–32.

## 1. WHY Views?
Suppose you repeatedly need employee name, salary, and department name. Rather than rewriting the same JOIN query each time, you can save the query definition as a View and query it by name.

## 2. What is a View?
A normal View is a **virtual table based on the result of a SQL query**. It can simplify complex queries, hide unnecessary columns, and help organize database access.

## 3. Create a View
```sql
CREATE VIEW employee_details AS
SELECT
    e.name,
    e.salary,
    d.department_name
FROM employees e
JOIN departments d
ON e.department_id = d.department_id;
```

Use it:
```sql
SELECT *
FROM employee_details;
```

## 4. Does a normal View store a separate copy of the result?
No. A normal View stores the query definition, not an independent copy of the result rows. When queried, data is retrieved from its underlying tables.

```sql
CREATE VIEW employee_view AS
SELECT name, salary
FROM employees;

SELECT *
FROM employee_view;
```

Remember:
- Table → stores data.
- Normal View → stores the query definition, not a separate copy of its result.

## 5. Learner Evaluation
1. View definition — learner correctly answered “virtual table based on the result of a SQL query.”
2. Command — correctly answered `CREATE VIEW`.
3. Whether a normal View independently stores data — learner said “idk”; explanation above was then provided.

The source marked Lesson 15 completed after explaining the third answer. No numeric score was recorded.
