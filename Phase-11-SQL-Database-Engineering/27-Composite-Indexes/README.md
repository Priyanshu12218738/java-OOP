# Lesson 27 — Composite Indexes

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 15–18 (continuation PDF lesson 28)

## 1. WHY — Why a Composite Index?
Source table:

| ID | Name | Department | City |
|---:|---|---|---|
| 1 | Aman | QA | Indore |
| 2 | Rahul | IT | Bhopal |
| 3 | Priya | QA | Indore |
| 4 | Neha | HR | Pune |

A frequently used query filters by both department and city:

```sql
SELECT *
FROM employees
WHERE department = 'QA'
  AND city = 'Indore';
```

We can create separate indexes, or one index over the combination of multiple columns.

## 2. WHAT — Definition
A **Composite Index** is an index created on more than one column.

```sql
CREATE INDEX idx_department_city
ON employees(department, city);
```

The index column order is:
1. department
2. city

## 3. HOW — Practical understanding
This index is suitable for the combined filter:

```sql
SELECT *
FROM employees
WHERE department = 'QA'
  AND city = 'Indore';
```

The PDF introduces the **Leftmost Prefix Rule**:
- An index on `(department, city)` can generally help a query filtering by `department` alone.
- It can generally help a query filtering by both `department` and `city`.
- A query filtering only by `city` generally cannot use this index equally well.

Column order matters. The leading column is important for how the composite index can be used.

## 4. Single-column vs Composite Index

| Single-column index | Composite index |
|---|---|
| Created on one column | Created on multiple columns |
| Example: `name` | Example: `(department, city)` |
| Useful for a single-column search | Useful for suitable multi-column filtering |

## 5. Practice answers (PDF pages 17–18)
1. A Composite Index is one index created on multiple columns.
2. It can contain more than one column.
3. In `CREATE INDEX idx_dept_city ON employees(department, city);`, the first column is `department`.
4. Yes. The `(department, city)` index can be useful for a department-only query because department is the leading column.
5. Generally no. It is not equally useful for a city-only query; composite index column order matters.

