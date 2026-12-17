# Lesson 4 — Duplicate Attendance Validation

**Phase:** 5 — Attendance Management  
**Status:** ✅ Logic passed — 10/10

## Objective
Prevent more than one attendance record for the same employee on the same date.

## Business Rule
A duplicate exists only when both are true:
1. Existing record employee ID equals the incoming record employee ID.
2. Existing record date equals the incoming record date.

Example: Employee 101 marked PRESENT and then ABSENT on 2026-11-20 is a duplicate and must be rejected.

## Correct Implementation
```java
public void markAttendance(Attendance attendance) {
    if (attendance == null) {
        throw new IllegalArgumentException(
            "Attendance cannot be null"
        );
    }

    for (Attendance record : records) {
        if (record.getEmployeeId() == attendance.getEmployeeId()
                && record.getDate().equals(attendance.getDate())) {
            throw new IllegalArgumentException(
                "Attendance already marked for this date!"
            );
        }
    }

    records.add(attendance);
}
```

## Why These Operators?

| Expression | Purpose |
|---|---|
| `==` | Compares primitive int employee IDs. |
| `.equals()` | Compares LocalDate values. |
| `&&` | Both employee ID and date must match. |
| `throw` | Rejects the invalid duplicate operation. |

The learner selected `&&` and the answer was accepted with **10/10**.

## Test Cases
- Same employee + same date → reject.
- Same employee + different date → allow.
- Different employee + same date → allow.
- Null Attendance input → reject.

## Learning Outcome
The unique attendance key for this in-memory design is the pair (employeeId, date), not employeeId alone.
