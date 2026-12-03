# Lesson 3 — Tables

<badge color="success">Complete</badge>

## 1. WHY Do We Need Tables?

A database needs an organized structure for information. In relational databases, data is stored in tables. Think of a table like an Excel sheet.

Example — Employees:

| ID | Name | Salary |
|---:|---|---:|
| 101 | Rahul | 25000 |
| 102 | Priya | 30000 |
| 103 | Neha | 28000 |

This table has 3 columns and 3 data rows.

## 2. Important Parts of a Table

### Column
Defines the type/property of information stored, such as ID, Name or Salary.

### Row
Represents one complete record.

Example: `101 | Rahul | 25000` is one employee record.

### Cell
An individual value at the intersection of a row and a column. Example: `Rahul`.

## 3. Create a Table Using SQL

```sql
CREATE TABLE employees (
    id INTEGER,
    name VARCHAR(100),
    salary NUMERIC(10, 2)
);
```

| SQL element | Meaning |
|---|---|
| CREATE TABLE | Create a new table |
| employees | Table name |
| id INTEGER | Integer value |
| name VARCHAR(100) | Variable-length string, maximum 100 characters |
| salary NUMERIC(10, 2) | Numeric value with 2 decimal places |

## 4. Insert Data into a Table

```sql
INSERT INTO employees
(id, name, salary)
VALUES
(101, 'Rahul', 25000);
```

## 5. Retrieve Data

```sql
SELECT * FROM employees;
```

The asterisk (`*`) means all columns.

## Practice Questions

1. What is the difference between a row and a column?
2. How many rows and columns are in this table?

| ID | Name | Age | City |
|---:|---|---:|---|
| 1 | Rahul | 23 | Indore |
| 2 | Priya | 24 | Bhopal |
| 3 | Amit | 22 | Jabalpur |

3. What does `VARCHAR(100)` mean?
4. Which SQL command creates a new table?

## Recorded Evaluation

- Q1: Correct — a column stores a specific type of information; a row represents a complete record.
- Q2: Correct — 4 columns and 3 data rows.
- Q3: Almost correct — it is a variable-length string type that can store up to 100 characters.
- Q4: Correct — `CREATE TABLE`.

The learner also correctly described the general form:

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype
);
```

**Result: Lesson 3 cleared.**