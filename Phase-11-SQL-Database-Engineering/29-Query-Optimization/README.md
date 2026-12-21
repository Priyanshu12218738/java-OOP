# Lesson 29 — Query Optimization

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 21–24 (continuation PDF lesson 30)

## 1. WHY — Why optimize queries?
For a table with a large number of employee records, retrieving every column and row when the application needs only a name is wasteful. Queries should retrieve only what is required and use database resources efficiently.

## 2. WHAT — Query Optimization
Query Optimization is the process of improving SQL queries so that:
- Execution time is reduced.
- Unnecessary data scanning is reduced.
- Database resources are used efficiently.
- Application performance improves.

## 3. HOW — Techniques shown in the PDF

### Technique 1: Avoid SELECT *
Not recommended:

```sql
SELECT *
FROM employees;
```

Better when only name and salary are required:

```sql
SELECT name, salary
FROM employees;
```

Retrieve only the required columns.

### Technique 2: Use a WHERE condition
Instead of retrieving every employee name:

```sql
SELECT name
FROM employees;
```

Filter the required records:

```sql
SELECT name
FROM employees
WHERE department = 'QA';
```

### Technique 3: Use a suitable index
Create an index on a frequently searched column:

```sql
CREATE INDEX idx_employee_department
ON employees(department);
```

### Technique 4: Avoid unnecessary JOINs
JOIN only the tables required for the result. Unnecessary JOINs can make a query more complex.

### Technique 5: Use LIMIT
If only ten records are needed:

```sql
SELECT name
FROM employees
LIMIT 10;
```

## 4. Practical optimization workflow
1. Execute the query.
2. Inspect `EXPLAIN ANALYZE`.
3. Identify slow operations.
4. Improve the query or indexes.
5. Compare the execution plan again.

## 5. Practice answers (PDF pages 23–24)
1. Query Optimization improves SQL queries to reduce execution time and use resources efficiently.
2. Avoid SELECT * because it retrieves unnecessary columns, increasing data transfer and processing.
3. An index can make locating records on frequently searched columns faster.
4. LIMIT sets the maximum number of rows returned.
5. Use PostgreSQL's `EXPLAIN ANALYZE` to inspect actual execution behavior.

