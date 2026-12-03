# Lesson 8 — DDL (Data Definition Language)

<badge color="success">Complete</badge>

## 1. WHY Do We Need DDL?

After learning to insert, read, update and delete data, we also need to:
- Create a new table.
- Add a new column to an existing table.
- Change a column's data type.
- Remove a table.

These operations are handled by DDL.

## 2. What Is DDL?

DDL stands for **Data Definition Language**. It is used to define and modify the structure of database objects.

## 3. Important DDL Commands

### CREATE — Create a New Table

```sql
CREATE TABLE students (
    id INTEGER,
    name VARCHAR(100)
);
```

### ALTER — Modify an Existing Table Structure

Add a column:

```sql
ALTER TABLE students
ADD COLUMN age INTEGER;
```

Remove a column:

```sql
ALTER TABLE students
DROP COLUMN age;
```

### DROP — Remove the Complete Table

```sql
DROP TABLE students;
```

The table and its data are removed.

### TRUNCATE — Remove All Rows

```sql
TRUNCATE TABLE students;
```

The table structure remains, but all rows are removed.

## 4. DROP vs TRUNCATE vs DELETE

| Command | What happens? |
|---|---|
| DELETE | Removes selected rows or all rows; supports WHERE |
| TRUNCATE | Removes all rows; does not support WHERE |
| DROP | Removes the entire table, including its structure and data |

Examples:

Remove only Rahul's record:

```sql
DELETE FROM students
WHERE name = 'Rahul';
```

Remove all rows but keep the table:

```sql
TRUNCATE TABLE students;
```

Remove the table itself:

```sql
DROP TABLE students;
```

The PDF classifies DELETE as DML and TRUNCATE as DDL.

## Practice Questions

1. What is the full form and purpose of DDL?
2. Write a query to add an `email VARCHAR(100)` column to an existing students table.
3. What is the difference between DELETE and TRUNCATE?
4. Which command removes the complete table?
5. Which commands can remove table data while keeping the table structure?

## Recorded Evaluation

- Q1: Correct — DDL defines and modifies database-object structure.
- Q2: Correct syntax; the table name was corrected from singular student to plural students.

```sql
ALTER TABLE students
ADD COLUMN email VARCHAR(100);
```

- Q3: Initially needed correction. DELETE can remove selected rows and supports WHERE; TRUNCATE removes all rows and has no WHERE clause. The source classifies DELETE as DML and TRUNCATE as DDL.
- Q4: Correct — `DROP TABLE students;`
- Q5: Correct — DELETE or TRUNCATE can remove data while retaining the table structure.

**Result: Lesson 8 cleared.**