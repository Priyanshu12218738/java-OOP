# Lesson 4 — Primary Key

<badge color="success">Complete</badge>

## 1. WHY Do We Need a Primary Key?

Imagine an employee table where names can repeat:

| Name | Department |
|---|---|
| Rahul | QA |
| Amit | Development |
| Rahul | HR |

If we need to update the first Rahul's record, identifying the correct record using only the name is difficult. Multiple employees can have the same name.

**Solution: Primary Key.**

## 2. What Is a Primary Key?

A Primary Key is a column or combination of columns that uniquely identifies every record in a table.

| Employee ID | Name | Department |
|---:|---|---|
| 101 | Rahul | QA |
| 102 | Amit | Development |
| 103 | Rahul | HR |

Employee ID is the Primary Key. Names may repeat, but Employee IDs cannot.

## 3. Primary Key Rules

1. **Unique:** duplicate values are not allowed.
2. **NOT NULL:** NULL values are not allowed.
3. A table can have only one Primary Key constraint.
4. A Primary Key can consist of a single column or multiple columns (composite primary key).

## 4. SQL Implementation

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50)
);
```

Here, `employee_id` is the Primary Key.

## 5. What Happens With a Duplicate?

```sql
INSERT INTO employees
VALUES (101, 'Rahul', 'QA');

INSERT INTO employees
VALUES (101, 'Amit', 'HR');
```

The second query fails because Employee ID 101 already exists.

## Practice Questions

1. Why do we need a Primary Key?
2. Can an employee's name be the Primary Key? Why?
3. Are duplicate values and NULL allowed in a Primary Key?
4. If employee ID 101 already exists, can a second employee also be assigned ID 101?

## Recorded Evaluation

All four answers were correct:
- A Primary Key uniquely identifies a record.
- A name is unsuitable because different employees can share the same name.
- Duplicate and NULL values are not allowed.
- Reusing ID 101 violates the Primary Key constraint and the insert fails.

**Result: Lesson 4 cleared (4/4).**