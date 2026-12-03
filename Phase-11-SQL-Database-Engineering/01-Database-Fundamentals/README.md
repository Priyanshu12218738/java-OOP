# Lesson 1 — Database Fundamentals

<badge color="success">Complete</badge>

## 1. WHY Do We Need a Database?

Imagine building an Employee Management System in Java and storing employee data in ordinary variables:

```java
String name = "Rahul";
int employeeId = 101;
String department = "QA";
```

Problems:
1. When the application closes, ordinary in-memory variable data is lost.
2. Managing data for many employees becomes difficult.
3. Searching, updating and deleting data becomes complicated.
4. Securely managing data becomes difficult in large applications.

**Solution — Database:** an organized collection of related data that lets us persistently store, retrieve, update and delete information.

## 2. What Is a Database?

A database is an organized collection of related data.

Example — Employee Database:

| ID | Name | Department |
|---:|---|---|
| 101 | Rahul | QA |
| 102 | Amit | Development |
| 103 | Priya | HR |

## 3. Important Database Terminology

| Term | Meaning |
|---|---|
| Data | Individual information, e.g. Rahul |
| Database | Collection of organized data |
| DBMS | Software used to manage databases |
| SQL | Language used to communicate with relational databases |
| Table | Data organized into rows and columns |
| Record / Row | One complete entry |
| Column | One property of the data |

## 4. What Is a DBMS?

DBMS means **Database Management System**. It is software used to create, store, retrieve, update and manage databases.

Examples mentioned in the source:
- PostgreSQL
- MySQL
- Oracle Database
- Microsoft SQL Server

## 5. What Is SQL?

SQL means **Structured Query Language**. It is the language used to give instructions to a relational DBMS.

Examples:

```sql
-- Retrieve all employees
SELECT * FROM employees;

-- Add a new employee
INSERT INTO employees
VALUES (104, 'Vikas', 'QA');

-- Update an employee name
UPDATE employees
SET name = 'Vikas Kumar'
WHERE id = 104;

-- Delete an employee
DELETE FROM employees
WHERE id = 104;
```

These are introductory examples; each command is studied in detail later.

## 6. PostgreSQL — Primary Database

PostgreSQL is the primary database for this phase. It is an open-source relational database management system (RDBMS), and will be used for practical SQL exercises and projects.

## Practice Questions

1. Why do we need a database? What can go wrong when data is stored only in Java variables?
2. What is the difference between a DBMS and SQL?
3. In the employee table, what do `101`, `Rahul` and `Department` represent?
4. Is PostgreSQL a programming language, a DBMS, or an SQL query?

## Recorded Evaluation

- Q1: Correct — application data needs persistent, organized storage; ordinary Java variables may be lost when the application terminates.
- Q2: Correct — DBMS is the software that manages the database; SQL is the language used to instruct it.
- Q3: Initially partially answered. Clarification: `101` is the record ID, `Rahul` is the employee name, and `Department` is a column name.
- Q4: Correct — PostgreSQL is an open-source RDBMS.

**Result: Lesson 1 cleared.**