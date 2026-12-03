# Lesson 9 — DML (Data Manipulation Language)

<badge color="warning">In Progress</badge>

## 1. WHY Do We Need DML?

DDL creates and modifies table structure. But how do we insert, update and delete the actual data stored inside a table? We use DML.

## 2. What Is DML?

DML stands for **Data Manipulation Language**. It is used to manipulate data stored inside database tables.

## 3. Important DML Commands

### INSERT — Add New Records

```sql
INSERT INTO students (id, name)
VALUES (1, 'Rahul');
```

### UPDATE — Modify Existing Records

```sql
UPDATE students
SET name = 'Rahul Sharma'
WHERE id = 1;
```

### DELETE — Remove Records

```sql
DELETE FROM students
WHERE id = 1;
```

## 4. DDL vs DML

| DDL | DML |
|---|---|
| Manages structure | Manipulates table data |
| CREATE | INSERT |
| ALTER | UPDATE |
| DROP | DELETE |
| TRUNCATE | — |

Remember: In SQL command classification, SELECT is commonly placed in **DQL (Data Query Language)**.

## Practice Questions

1. Explain the full form and purpose of DML.
2. Insert an employee into `employees` with ID 110, name Aman, age 25 and salary 40000.
3. Update employee ID 110's salary to 45000.
4. Delete employee ID 110.
5. Is ALTER TABLE DDL or DML? Why?

## Correct Query Forms

### Q2 — INSERT

The attempted query used SET and WHERE with INSERT. These are not used for this INSERT form. Specify the columns and corresponding values:

```sql
INSERT INTO employee (id, name, age, salary)
VALUES (110, 'Aman', 25, 40000);
```

Remember:
- INSERT INTO specifies the table and columns.
- VALUES supplies the values to insert.
- String values are enclosed in single quotes.
- WHERE is not used in this INSERT statement.

### Q3 — UPDATE

```sql
UPDATE employee
SET salary = 45000
WHERE id = 110;
```

The submitted query was correct. WHERE id = 110 ensures only employee 110 is updated.

### Q4 — DELETE

The submitted query omitted FROM. Correct PostgreSQL syntax:

```sql
DELETE FROM employee
WHERE id = 110;
```

### Q5 — ALTER

Correct: ALTER is DDL because it changes database-object structure, such as adding or removing a column.

```sql
ALTER TABLE employee
ADD COLUMN email VARCHAR(100);
```

## Recorded Evaluation

- Q1: Correct — DML means Data Manipulation Language and manipulates data inside database tables.
- Q2: Incorrect syntax initially; corrected form is shown above.
- Q3: Correct.
- Q4: Almost correct; corrected by adding FROM.
- Q5: Correct — ALTER is DDL.

**Recorded score: 4/5.**

## Pending Final Check — Do Not Mark Complete Yet

Suppose the employee table has 100 employees and this query is executed:

```sql
UPDATE employee
SET salary = 50000;
```

**Question:** Exactly what will happen, and why?

The PDF ends by asking this question. Its answer is not recorded yet. Answer it before marking Lesson 9 complete and moving to Lesson 10 — DQL.