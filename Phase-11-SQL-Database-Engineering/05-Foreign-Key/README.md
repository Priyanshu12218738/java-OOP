# Lesson 5 — Foreign Key

<badge color="success">Complete</badge>

## 1. WHY Do We Need a Foreign Key?

Consider two tables.

**Employees**

| Employee ID | Name | Department ID |
|---:|---|---:|
| 101 | Rahul | 1 |
| 102 | Amit | 2 |
| 103 | Priya | 1 |

**Departments**

| Department ID | Department Name |
|---:|---|
| 1 | QA |
| 2 | Development |

Suppose an employee is assigned Department ID 99, but Department 99 does not exist. A Foreign Key helps enforce the relationship and prevent an invalid reference.

## 2. What Is a Foreign Key?

A Foreign Key is a column or combination of columns that references a key in another table (the source describes a Primary Key or eligible unique key).

- `Departments.department_id` — Primary Key in the parent table.
- `Employees.department_id` — Foreign Key in the child table.

## 3. SQL Implementation

Create the parent table first:

```sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(100)
);
```

Then create the child table:

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department_id INTEGER,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

## 4. What Happens When We Insert Data?

Valid reference:

```sql
INSERT INTO departments
VALUES (1, 'QA');

INSERT INTO employees
VALUES (101, 'Rahul', 1);
```

This is allowed because Department ID 1 exists.

Invalid reference:

```sql
INSERT INTO employees
VALUES (102, 'Amit', 99);
```

This is rejected because Department ID 99 does not exist in the parent table.

**Important:** A Foreign Key column can contain NULL by default unless a NOT NULL constraint is also applied.

## 5. Primary Key vs Foreign Key

| Property | Primary Key | Foreign Key |
|---|---|---|
| Purpose | Uniquely identifies a record | Establishes/enforces a relationship |
| Duplicate values | Not allowed | Allowed |
| NULL | Not allowed | Can be allowed |
| Columns | Single or composite | Single or composite |
| Per table | One PK constraint | Multiple FK constraints are possible |

Multiple employees can reference the same Department ID. Therefore, duplicate Foreign Key values are valid.

## 6. Parent and Child Table Clarifications

If Departments contains only IDs 1 and 2:
- Adding Department ID 5 to the Departments table is allowed if ID 5 does not already exist.
- Adding an employee with Department ID 5 is rejected while Department 5 does not exist in the parent table.

Not every table must have a Foreign Key. A child table in a relationship has a Foreign Key reference, but an independent table can have none.

Example of an independent table:

```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(100)
);
```

This table has no Foreign Key, and that is valid.

Remember:
- Every Foreign Key references a key in another table or a referenced table.
- Every table does not need a Foreign Key.
- A table can have multiple Foreign Keys.

## 7. Multiple Foreign Keys and Self-Referencing Foreign Key

A table can have two Foreign Keys, for example `department_id` and `manager_id`:

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department_id INTEGER,
    manager_id INTEGER,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id),
    FOREIGN KEY (manager_id)
        REFERENCES employees(employee_id)
);
```

- `department_id` references Departments.
- `manager_id` references the same Employees table.

A table referencing itself is called a **Self-Referencing Foreign Key**.

## Practice Questions and Concept Check

1. What is the difference between a Primary Key and a Foreign Key?
2. If Departments has only IDs 1 and 2, can an employee be inserted with Department ID 5?
3. Can multiple employees reference the same Department ID?
4. Are duplicate Foreign Key values allowed?
5. Does every child table necessarily have a Foreign Key?
6. If the Foreign Key constraint is removed, can Department ID 99 be inserted without the database validating that reference?
7. Can Employees have two Foreign Keys, such as `department_id` and `manager_id`?

## Recorded Evaluation

- Initial PK/FK comparison was partially correct; correction: both can be single-column or composite.
- Department ID 5 can be inserted into Departments if it is not already present; an employee cannot reference it until it exists.
- Multiple employees can reference the same department; duplicate FK values are allowed.
- Not every table needs an FK; the independent Products table is a valid example.
- Multiple FKs in one table are allowed.
- A table can reference itself through `manager_id`.

**Result: Lesson 5 cleared (final concept check 3/3).**