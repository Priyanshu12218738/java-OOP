# Lesson 9 — DML (Data Manipulation Language)

**Status:** <badge color="success">Completed — 4/5 evaluation plus final check correct</badge>  
**Source:** Updated Phase 5 PDF, pages 1–2 and 42–43 of the document sequence.

## 1. WHY Do We Need DML?
DDL creates and modifies table structure. To insert, update, and delete the actual data stored inside a table, we use DML.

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

SELECT is commonly classified as **DQL (Data Query Language)**.

## 5. Practice Questions and Correct Query Forms

1. Explain the full form and purpose of DML.
2. Insert an employee into `employee` with ID 110, name Aman, age 25 and salary 40000.
3. Update employee ID 110's salary to 45000.
4. Delete employee ID 110.
5. Is ALTER TABLE DDL or DML? Why?

### Q2 — INSERT
The attempted query used SET and WHERE with INSERT. Correct form:

```sql
INSERT INTO employee (id, name, age, salary)
VALUES (110, 'Aman', 25, 40000);
```

- INSERT INTO specifies the table and columns.
- VALUES supplies the values to insert.
- String values use single quotes.
- WHERE is not used in this INSERT statement.

### Q3 — UPDATE
```sql
UPDATE employee
SET salary = 45000
WHERE id = 110;
```
The submitted query was correct. WHERE ensures only employee 110 is updated.

### Q4 — DELETE
The submitted query omitted FROM. Correct syntax:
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

## 6. Recorded Evaluation
- Q1: Correct — DML means Data Manipulation Language and manipulates table data.
- Q2: Incorrect syntax initially; corrected form shown above.
- Q3: Correct.
- Q4: Almost correct; corrected by adding FROM.
- Q5: Correct — ALTER is DDL.

**Recorded score: 4/5.**

## 7. Final Check — No WHERE Clause

Question: Suppose the employee table has 100 employees and this query executes:
```sql
UPDATE employee
SET salary = 50000;
```

Learner's answer: all employees' salary column values become 50000.

**Evaluation: Correct.** Since there is no WHERE clause, SQL does not restrict the update to a particular employee. Every row in the employee table is updated.

Remember:
- UPDATE without WHERE → all rows are updated.
- DELETE without WHERE → all rows are deleted.

The source explicitly marks **Lesson 9 — DML Completed** after this answer.
