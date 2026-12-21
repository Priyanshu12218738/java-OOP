# Lesson 25 — Denormalization

**Status:** Concept and source practice covered  
**PDF coverage:** Pages 9–12 (continuation PDF lesson 26)

## 1. WHY — Why Denormalization?
Normalization divides data into related tables. To retrieve employee names together with department names, a JOIN is needed. In large databases, frequent complex JOINs can affect read performance.

The source example starts with:

**Employees**

| ID | Name | Dept_ID |
|---:|---|---:|
| 1 | Aman | 101 |
| 2 | Rahul | 102 |

**Departments**

| Dept_ID | Dept_Name |
|---:|---|
| 101 | QA |
| 102 | Development |

To retrieve the department name:

```sql
SELECT e.name, d.dept_name
FROM employees e
JOIN departments d
  ON e.dept_id = d.dept_id;
```

## 2. WHAT — Definition
**Denormalization** is a technique in which redundant data is intentionally added to tables to improve performance.

| Normalization | Denormalization |
|---|---|
| Redundancy is reduced | Redundancy is intentionally increased |
| Focus on data consistency | Focus on read performance |
| Tables are divided | Tables may be combined or duplicate data stored |
| JOINs may be required | JOINs may be reduced |

## 3. HOW — Denormalized Example
The source combines the department name into the employee records:

| ID | Name | Dept_ID | Dept_Name |
|---:|---|---:|---|
| 1 | Aman | 101 | QA |
| 2 | Rahul | 102 | Development |

Now the department name can be read without a JOIN:

```sql
SELECT name, dept_name
FROM employees;
```

## 4. Disadvantage
If the QA department name changes, multiple employee records may need updating. Missing one can cause an **Update Anomaly** and inconsistent data.

## 5. Real-world usage listed in the PDF
- Reporting systems
- Data warehouses
- Analytics dashboards
- Read-heavy applications

## 6. Practice answers (PDF page 12)
1. Denormalization means intentionally storing redundant data to improve performance.
2. Redundancy increases.
3. Main purpose: improve read performance and reduce frequently required JOINs.
4. Disadvantages include update anomalies and risk of data inconsistency.
5. No. Use it only when performance requirements justify the trade-off; unnecessary duplicate data is difficult to maintain.

