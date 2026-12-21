# Lesson 26 — Indexes

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 13–15 (continuation PDF lesson 27)

## 1. WHY — Why an Index?
Suppose an employees table contains 100,000 rows and we need to find Aman:

```sql
SELECT *
FROM employees
WHERE name = 'Aman';
```

Without an index, the database may need to check every row. This is a **Full Table Scan**.

The PDF compares it to finding a topic in a book:
- Without an index: check every page.
- With an index: use the book's index to locate the page.

## 2. WHAT — Definition
An **Index** is an additional data structure that helps the database search for records efficiently. Its main purpose is to improve searching and query performance.

## 3. HOW — PostgreSQL
Create an index:

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Run the query:

```sql
SELECT *
FROM employees
WHERE name = 'Aman';
```

PostgreSQL's query planner decides whether using the index is beneficial.

Remove the index:

```sql
DROP INDEX idx_employee_name;
```

## 4. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Searching can be faster | Extra storage is required |
| Filtering can be faster | INSERT operations may become slower |
| JOIN performance may improve | UPDATE/DELETE incur index-maintenance overhead |

**Important:** PostgreSQL does not automatically use an index for every query. Its query planner chooses whether an index is beneficial.

## 5. Interview point
Should every column be indexed? **No.** Indexes consume storage and add overhead to INSERT, UPDATE and DELETE operations.

## 6. Practice answers (PDF page 15)
1. An index is an additional data structure that helps the database search records efficiently.
2. Improve searching and query performance.
3. A Full Table Scan may occur; the database potentially checks every row.
4. Advantage: faster searching. Disadvantage: extra storage and write-operation overhead.
5. No. The PostgreSQL query planner decides whether an index is useful.

