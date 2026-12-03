# Lesson 7 — CRUD Operations

<badge color="success">Complete</badge>

## 1. WHY Do We Need CRUD?

In an Employee Management System, we need to:
- Add a new employee.
- Read/view employee details.
- Update an existing employee's salary.
- Delete an employee's record.

These operations are collectively called CRUD.

**CRUD = Create, Read, Update, Delete.**

## 2. The Four CRUD Operations

### C — CREATE: Insert New Data

```sql
INSERT INTO employees
(employee_id, name, age, salary)
VALUES (101, 'Rahul', 23, 25000);
```

### R — READ: Retrieve Data

```sql
SELECT * FROM employees;
```

### U — UPDATE: Modify Existing Data

```sql
UPDATE employees
SET salary = 30000
WHERE employee_id = 101;
```

### D — DELETE: Remove Data

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

## 3. Important: WHERE Clause

This is especially important for UPDATE and DELETE.

```sql
UPDATE employees
SET salary = 30000;
```

There is no WHERE condition, so the salary of **all employees** will become 30000.

Similarly:

```sql
DELETE FROM employees;
```

This removes all records from the table.

Always check the WHERE condition carefully when updating or deleting records.

## Practice Questions

1. What is the full form of CRUD?
2. Write a query to insert employee ID 105, name Amit, age 24 and salary 35000.
3. Write a query to update employee ID 105's salary to 40000.
4. Write a query to delete employee ID 105.
5. What happens if an UPDATE query has no WHERE condition?

## Recorded Evaluation

- Q1: Correct — Create, Read, Update, Delete.
- Q2: Almost correct. The string Amit must be in single quotes.

Correct query:
```sql
INSERT INTO employees
(employee_id, name, age, salary)
VALUES (105, 'Amit', 24, 35000);
```

- Q3: SQL syntax was correct, but the submitted value was 4000 instead of the requested 40000.

Expected query:
```sql
UPDATE employees
SET salary = 40000
WHERE employee_id = 105;
```

- Q4: Correct.

```sql
DELETE FROM employees
WHERE employee_id = 105;
```

- Q5: Correct — without WHERE, the UPDATE affects all employees; DELETE without WHERE can remove all records.

**Result: Lesson 7 cleared.**