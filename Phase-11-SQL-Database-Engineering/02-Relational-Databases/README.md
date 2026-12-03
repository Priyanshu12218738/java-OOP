# Lesson 2 — Relational Databases

<badge color="success">Complete</badge>

## 1. WHY Do We Need a Relational Database?

Imagine an Employee Management System with 100 employees. Each employee record could contain:
- Employee ID
- Employee Name
- Department
- Department Manager
- Department Location

If the manager and location of the same department are repeated in every employee record, duplicate data is created.

Example:

| Employee | Department | Manager |
|---|---|---|
| Rahul | QA | Amit |
| Priya | QA | Amit |
| Vikas | QA | Amit |
| Neha | HR | Suresh |

The QA department manager's information is repeated. A relational database lets us organize related information into separate tables and establish relationships between them.

## 2. How Does It Work?

**Employees table**

| Employee ID | Name | Department ID |
|---:|---|---:|
| 101 | Rahul | 1 |
| 102 | Priya | 1 |
| 103 | Neha | 2 |

**Departments table**

| Department ID | Department Name |
|---:|---|
| 1 | QA |
| 2 | HR |

The Department ID connects employees to their respective department.

- Employees table contains Department ID.
- Departments table also contains Department ID.
- The relationship is made through this common column.
- Primary Key and Foreign Key are the concepts used to establish and enforce this relationship; they are covered in the following lessons.

## 3. Important Concept

**Relational Database = Data stored in tables + Relationships between tables.**

Examples in the source: PostgreSQL, MySQL and Oracle Database.

## Important Clarification

The Employee ID in one table does not need to equal the Department ID in the other table. The matching relationship is:

```sql
Employees.Department_ID = Departments.Department_ID
```

Only the department reference values are matched.

## Practice Questions

1. Why is data divided into separate tables in a relational database?
2. If 50 employees belong to the same QA department, should the department manager's name be stored in every employee record? Why?
3. If Employees.Department ID is 1 and Department ID 1 in the Departments table means QA, which department does the employee belong to?

## Recorded Evaluation

- Q1: Correct — separating repeated information reduces duplicate data, makes maintenance easier and allows relationships between tables.
- Q2: Correct — store department information in the Departments table and keep the Department ID reference in Employees.
- Q3: Correct — the employee belongs to QA.

**Result: Lesson 2 cleared.**