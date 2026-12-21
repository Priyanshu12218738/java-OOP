# Lesson 24 — Normalization (1NF, 2NF, 3NF & BCNF)

**Status:** Concept and source practice covered (1NF–BCNF)  
**PDF coverage:** Pages 1–9 (continuation PDF lessons 22–25)

## 1. WHY Normalization?
Normalization organizes related data into tables to reduce unnecessary duplication and prevent anomalies. The examples in this lesson show repeated values and dependencies that should be stored in appropriate tables.

Common problems:
- **Redundancy:** the same fact is stored repeatedly.
- **Update anomaly:** the same fact must be changed in several rows.
- **Insertion/deletion anomalies:** storing or removing one fact unintentionally affects another.

## 2. First Normal Form (1NF)

**Rule:** every cell contains one atomic (single) value; do not store multiple values in one cell.

Example that violates 1NF:

| ID | Name | Skills |
|---:|---|---|
| 1 | Aman | Java, SQL |
| 2 | Rahul | Python |

Aman's Skills cell contains multiple values. Individual skills become harder to search, update and manage.

1NF version:

| ID | Name | Skill |
|---:|---|---|
| 1 | Aman | Java |
| 1 | Aman | SQL |
| 2 | Rahul | Python |

### 1NF practice answers (PDF page 1)
1. Full form: First Normal Form.
2. Main rule: each cell must contain one atomic value.
3. The table with Aman → `Java, SQL` in one Skills cell does not follow 1NF.
4. Multiple values in one cell make individual skills difficult to search, update and manage.
5. Split the values into separate rows, one skill per row.

## 3. Second Normal Form (2NF)

### WHY — Partial Dependency
Example:

| Student_ID | Course_ID | Student_Name | Course_Name |
|---:|---:|---|---|
| 1 | 101 | Aman | Java |
| 1 | 102 | Aman | SQL |
| 2 | 101 | Rahul | Java |

Composite primary key: `(Student_ID, Course_ID)`.

- `Student_Name` depends only on `Student_ID`.
- `Course_Name` depends only on `Course_ID`.
- These non-key attributes do not depend on the complete composite key.

This is **Partial Dependency**.

### WHAT — 2NF rules
1. The table must already be in 1NF.
2. Every non-key column must depend on the whole candidate key.
3. Partial dependency must not exist.

### HOW — Decomposition
**Students**

| Student_ID | Student_Name |
|---:|---|
| 1 | Aman |
| 2 | Rahul |

**Courses**

| Course_ID | Course_Name |
|---:|---|
| 101 | Java |
| 102 | SQL |

**Enrollments**

| Student_ID | Course_ID |
|---:|---:|
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

Now Student_Name depends on Student_ID, Course_Name depends on Course_ID, and enrollment depends on the Student_ID + Course_ID combination.

### 2NF practice answers (PDF pages 3–4)
1. Second Normal Form.
2. The table must first be in 1NF.
3. Partial dependency means a non-key column depends on only part of a composite primary key, not the whole key.
4. Yes. Student_Name depends only on Student_ID while the composite key is (Student_ID, Course_ID).
5. Remove partial dependency and reduce redundancy.

## 4. Third Normal Form (3NF)

### WHY — Transitive Dependency
Example:

| Employee_ID | Employee_Name | Department_ID | Department_Name |
|---:|---|---:|---|
| 1 | Aman | 101 | QA |
| 2 | Rahul | 102 | Development |
| 3 | Priya | 101 | QA |

Dependencies:
- Employee_ID → Employee_Name
- Employee_ID → Department_ID
- Department_ID → Department_Name

Department_Name depends on Employee_ID indirectly through Department_ID. This is a **Transitive Dependency**.

### WHAT — 3NF rules
1. The table must already be in 2NF.
2. Non-key attributes should not depend on another non-key attribute.
3. Transitive dependency must be removed.

Rule quoted in the PDF: “Non-key column should depend on the key, the whole key, and nothing but the key.”

### HOW — Decomposition
**Employees**

| Employee_ID | Employee_Name | Department_ID |
|---:|---|---:|
| 1 | Aman | 101 |
| 2 | Rahul | 102 |
| 3 | Priya | 101 |

**Departments**

| Department_ID | Department_Name |
|---:|---|
| 101 | QA |
| 102 | Development |

### 3NF practice answers (PDF page 6)
1. Third Normal Form.
2. The table must first be in 2NF.
3. A non-key attribute depends on another non-key attribute instead of directly depending on the key.
4. Yes. Department_Name indirectly depends on Employee_ID through Department_ID.
5. Remove transitive dependency and reduce redundancy.

## 5. Boyce-Codd Normal Form (BCNF)

### WHY
Even after 3NF, some special designs can retain redundancy. BCNF is introduced as a stricter version of 3NF.

### WHAT
For every functional dependency `X → Y`, **X must be a super key**. The determinant must be able to uniquely identify a row.

### HOW — Source example
Assumptions:
- One instructor teaches only one course.
- One student-course combination has one instructor.

| Student | Course | Instructor |
|---|---|---|
| Aman | Java | Rahul |
| Priya | Java | Rahul |
| Aman | SQL | Neha |

Functional dependencies:
- (Student, Course) → Instructor
- Instructor → Course

Rahul can teach Java to multiple students, so Instructor does not uniquely identify a row. Instructor is not a super key; therefore Instructor → Course violates BCNF.

Decompose into:

**Instructor_Course**

| Instructor | Course |
|---|---|
| Rahul | Java |
| Neha | SQL |

**Student_Instructor**

| Student | Instructor |
|---|---|
| Aman | Rahul |
| Priya | Rahul |
| Aman | Neha |

### BCNF practice answers (PDF page 9)
1. Boyce-Codd Normal Form.
2. BCNF is stricter than 3NF.
3. Every determinant must be a super key.
4. Yes. If Instructor → Course and Instructor is not a super key, BCNF is violated.
5. Handle dependencies whose determinant is not a super key, reducing additional redundancy and anomalies.

## Progress
- [x] 1NF explained and five practice answers recorded.
- [x] 2NF explained and five practice answers recorded.
- [x] 3NF explained and five practice answers recorded.
- [x] BCNF explained and five practice answers recorded.

The source's practice answers are recorded here. This status reflects the PDF's supplied answer-and-next transcript; it is not an independent new assessment.

