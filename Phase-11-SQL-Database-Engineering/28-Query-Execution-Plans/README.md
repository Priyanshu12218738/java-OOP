# Lesson 28 — Query Execution Plans

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 18–21 (continuation PDF lesson 29)

## 1. WHY — Why inspect an execution plan?
When a query is slow, we need to understand:
- Is the database scanning the table or using an index?
- Where is the work happening?
- How many rows are being scanned?
- Why might the query be slow?

## 2. WHAT — Query Execution Plan
A **Query Execution Plan** is a roadmap describing the operations the database will perform to execute a SQL query.

In PostgreSQL, use `EXPLAIN`.

## 3. HOW — PostgreSQL example
Query:

```sql
SELECT *
FROM employees
WHERE department = 'QA';
```

Inspect its estimated plan:

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department = 'QA';
```

Example output:

```text
Seq Scan on employees
  Filter: (department = 'QA')
```

- **Seq Scan** means Sequential Scan: rows are checked sequentially.
- **Filter** means only records matching the QA condition are returned.

## 4. EXPLAIN vs EXPLAIN ANALYZE

| EXPLAIN | EXPLAIN ANALYZE |
|---|---|
| Shows an estimated execution plan | Executes the query and reports actual execution statistics |
| Shows estimated cost and rows | Shows actual timing and actual rows |
| Does not execute the query | Executes the query |

**Safety note from the PDF:** EXPLAIN ANALYZE actually executes the statement. Use care with statements such as UPDATE and DELETE.

## 5. Important scan types
1. **Sequential Scan:** scans table rows.
2. **Index Scan:** uses an index to locate matching rows.
3. **Bitmap Index Scan:** collects matching row locations from an index and then accesses those rows efficiently.

An Index Scan is not always faster than a Sequential Scan. For a small table or a query returning many rows, a Sequential Scan may be faster.

## 6. Interview answers (PDF page 21)
1. Query Execution Plan: a roadmap of the operations used to execute a query.
2. PostgreSQL command: `EXPLAIN`.
3. EXPLAIN shows an estimated plan; EXPLAIN ANALYZE executes the query and reports actual statistics.
4. Sequential Scan checks table rows sequentially.
5. No. A Sequential Scan can be faster for small tables or when many rows are needed.

