# Normalization and First Normal Form (1NF)

**Status:** <badge color="warning">Normalization introduced; 1NF practice pending</badge>  
**Source:** Updated Phase 5 PDF, pages 45–50.

## 1. WHY Normalization?
The PDF starts with a Student table where course and instructor details repeat:

| Student ID | Student Name | Course | Instructor |
|---:|---|---|---|
| 1 | Aman | Java | Rahul |
| 2 | Priya | Java | Rahul |
| 3 | Neha | Python | Amit |
| 4 | Raj | Java | Rahul |

Java and instructor Rahul appear repeatedly. If Rahul's name changes, multiple records must be updated; missing one can create inconsistent data. Normalization helps organize related data and reduce unnecessary duplication.

## 2. What is Normalization?
Normalization is the process of organizing database tables to reduce data redundancy and improve data integrity.

## 3. Problems Normalization Helps Solve

1. **Data Redundancy:** Same information is stored unnecessarily multiple times. Example: Rahul's instructor name repeated in every Java student's record.
2. **Update Anomaly:** The same information must be changed in multiple places; missing one update can leave inconsistent data.
3. **Insertion Anomaly:** Some information cannot be inserted independently because another piece of information is required.
4. **Deletion Anomaly:** Deleting one record accidentally removes other important information.

## 4. Normalization Stages Introduced

| Normal Form | Main rule from the PDF |
|---|---|
| 1NF | Atomic values; no repeating groups |
| 2NF | 1NF + no partial dependency |
| 3NF | 2NF + no transitive dependency |
| BCNF | Every determinant must be a candidate key |

The PDF says these stages will be studied individually. Only 1NF begins in the current document.

## 5. Lesson 21 — Normalization Practice Answers
The learner requested answers and then to continue. The source supplied:
- Main purpose: organize database tables, reduce redundancy, improve integrity.
- Data redundancy: same information unnecessarily stored multiple times.
- Repeated instructor name in 100 student records: data redundancy.
- Update anomaly: repeated values must be updated in multiple records; missing an update creates inconsistency.
- Four stages listed: 1NF, 2NF, 3NF, BCNF.

## 6. Lesson 22 — First Normal Form (1NF)

### WHY 1NF?
The source shows a table where multiple subjects are stored in one cell:

| Student ID | Name | Subjects |
|---:|---|---|
| 1 | Aman | Java, SQL |
| 2 | Rahul | Python, C++ |
| 3 | Priya | Java, Python |

This makes individual subjects harder to search, filter, and manage.

### What is 1NF?
First Normal Form's main rule: **every column should contain atomic (single) values**. One cell should contain one value.

### Convert the example to 1NF

| Student ID | Name | Subject |
|---:|---|---|
| 1 | Aman | Java |
| 1 | Aman | SQL |
| 2 | Rahul | Python |
| 2 | Rahul | C++ |

Important rules introduced:
- Each cell contains a single value.
- No multiple values in one cell.
- No repeating groups of columns.
- Each row should be identifiable.

## 7. 1NF Practice — Pending
The PDF asks:
1. What is the full form of 1NF?
2. What is its main rule?
3. Does a table with `Skills = 'Java, SQL'` in one cell follow 1NF?
4. What is the problem when one cell stores Java, SQL, Python?
5. What change converts that table to 1NF?

The document ends before the learner answers these questions. Keep this lesson in progress; do not mark 1NF or the broader Normalization topic complete.

## Scope Note
The updated PDF ends at 1NF practice. It does not yet provide the detailed lessons for 2NF, 3NF, BCNF, Denormalization, Indexes, or the remaining database-engineering syllabus topics.
