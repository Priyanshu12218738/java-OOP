# Lesson 6 — Database Constraints

<badge color="success">Complete</badge>

## 1. WHY Do We Need Constraints?

Imagine invalid employee data being inserted:

| ID | Name | Age | Salary |
|---:|---|---:|---:|
| 101 | Rahul | 23 | 25000 |
| 102 | NULL | -5 | -1000 |
| 103 | Amit | 22 | 30000 |

Problems include a missing employee name, negative age and negative salary. Constraints prevent invalid data and maintain data accuracy and integrity.

## 2. What Are Constraints?

Constraints are rules applied to table columns to maintain data accuracy and integrity.

The six constraints covered in the PDF:

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies records |
| FOREIGN KEY | Maintains relationships |
| NOT NULL | Prevents NULL values |
| UNIQUE | Prevents duplicate values |
| CHECK | Validates a condition |
| DEFAULT | Provides a default value |

## 3. Practical PostgreSQL Example

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    age INTEGER CHECK (age >= 18),
    salary NUMERIC(10,2) CHECK (salary > 0),
    status VARCHAR(20) DEFAULT 'Active'
);
```

### Understand Each Constraint

**NOT NULL**
```sql
name VARCHAR(100) NOT NULL
```
Name is compulsory.

**UNIQUE**
```sql
email VARCHAR(150) UNIQUE
```
Duplicate non-NULL email values are not allowed. PostgreSQL's ordinary UNIQUE constraint permits multiple NULL values.

**CHECK**
```sql
age INTEGER CHECK (age >= 18)
```
Age must be 18 or greater. An insert with age 15 fails this check.

**DEFAULT**
```sql
status VARCHAR(20) DEFAULT 'Active'
```
If status is not supplied, the default value Active is stored.

## 4. UNIQUE vs PRIMARY KEY

| Property | UNIQUE | PRIMARY KEY |
|---|---|---|
| Duplicate values | Not allowed | Not allowed |
| NULL | Allowed in PostgreSQL ordinary UNIQUE | Not allowed |
| Per table | Multiple UNIQUE constraints allowed | Only one PK constraint |
| Purpose | Enforces uniqueness | Uniquely identifies a record |

A Primary Key is a constraint, not merely a label assigned to a column. It enforces both uniqueness and NOT NULL.

## Practice Questions

1. What is the difference between NOT NULL and UNIQUE?
2. What happens if age 15 is inserted with `CHECK(age >= 18)`?
3. If status is omitted and `DEFAULT 'Active'` is defined, what is stored?
4. Are UNIQUE and PRIMARY KEY the same? Explain.

## Recorded Evaluation

- Q1: Correct — NOT NULL requires a value; UNIQUE prevents duplicate non-NULL values.
- Q2: Correct — the query fails because 15 is less than 18.
- Q3: Correct — Active is stored by default.
- Q4: Concept correct, technical clarification added: a Primary Key uniquely identifies a record and enforces uniqueness plus NOT NULL. PostgreSQL ordinary UNIQUE allows multiple NULL values; multiple UNIQUE constraints are possible, but only one PK constraint exists per table.

**Result: Lesson 6 cleared.**