# Phase 5 — Attendance Management

**Source status:** ✅ Completed in the uploaded conversation  
**Follow-on extension:** 🔄 LEAVE + dedicated ISP extension tracked separately

## Phase Goal
Track one employee's attendance for a calendar date, prevent duplicate records, display attendance history, and calculate a summary. Attendance data and operations remain separate from Employee profile management.

## Lesson Index

| Lesson | Topic | Source-derived coverage | Evidence |
|---|---|---|---|
| [Lesson 1 — Attendance Design](Lesson-01-Attendance-Design/README.md) | Responsibilities | Attendance stores employee ID, date, status; AttendanceService marks, checks, and displays records. | Design answer: employeeId only; 9/10 |
| [Lesson 2 — Attendance Model](Lesson-02-Attendance-Model/README.md) | Attendance + enum | Private employeeId, LocalDate date, AttendanceStatus status; constructor, getters, positive ID and null validation. | Model explained |
| [Lesson 3 — AttendanceService Structure](Lesson-03-AttendanceService-Structure/README.md) | Collection and service | `List<Attendance>`, initialized with `new ArrayList<>()`; reject null attendance. | Correct collection choice; 10/10 |
| [Lesson 4 — Duplicate Attendance Validation](Lesson-04-Duplicate-Attendance-Validation/README.md) | Business rule | One record per employee per date; compare ID with `==`, date with `.equals()`, combine with `&&`. | Correct operator; 10/10 |
| [Lesson 5 — Display Attendance](Lesson-05-Display-Attendance/README.md) | Attendance history | Loop through records, filter by employee ID, use a found flag, print no-record message. | Solution walkthrough |
| [Lesson 6 — Attendance Summary](Lesson-06-Attendance-Summary/README.md) | Counters | Count PRESENT and ABSENT separately; total = present + absent. | Solution walkthrough |
| [Lesson 7 — Main Integration](Lesson-07-Main-Integration/README.md) | Integration and review | Add three records and verify summary output; review SRP/OCP/LSP/ISP/DIP. | Integration output passed |

## Data Model

The source used this attendance example:

| Employee ID | Date | Status |
|---:|---|---|
| 101 | 2026-11-20 | PRESENT |
| 102 | 2026-11-20 | ABSENT |
| 103 | 2026-11-20 | PRESENT |

`AttendanceStatus` in the source:
```java
public enum AttendanceStatus {
    PRESENT,
    ABSENT
}
```

The Attendance model uses:
```java
private int employeeId;
private LocalDate date;
private AttendanceStatus status;
```

Constructor requirements:
- employeeId must be positive; reject `employeeId <= 0`.
- date and status must not be null.
- Provide getters for all three fields.
- Import `java.time.LocalDate`.

The learner chose to store only employeeId rather than the entire Employee object. The review accepted this for the current design because it avoids an unnecessary dependency and keeps the record lightweight (9/10).

## AttendanceService — Source Logic

The service stores records as:
```java
private List<Attendance> records;

public AttendanceService() {
    records = new ArrayList<>();
}
```

Reject a null record before processing:
```java
if (attendance == null) {
    throw new IllegalArgumentException("Attendance cannot be null");
}
```

Duplicate business rule: two records are duplicates only when **both** employee ID and date match. The source implementation checks:
```java
for (Attendance record : records) {
    if (record.getEmployeeId() == attendance.getEmployeeId()
            && record.getDate().equals(attendance.getDate())) {
        throw new IllegalArgumentException(
            "Attendance already marked for this date!"
        );
    }
}
records.add(attendance);
```

Concepts reviewed:
- `==` compares primitive int employee IDs.
- `.equals()` compares LocalDate values.
- `&&` requires both conditions to be true.
- `throw` rejects the invalid operation.

## Display Attendance

Method: `displayAttendance(int employeeId)`

Required behaviour:
1. Loop through all records.
2. Display only records whose employee ID matches.
3. Set a `found` flag when a match is printed.
4. If no match exists, print exactly: `No attendance records found!`

The source solution displayed employee ID, date, and status for every matching record.

## Attendance Summary

The source solution used two counters:
- `presentDays`
- `absentDays`

For each record belonging to the requested employee, increment the matching counter by comparing enum values. The example input had PRESENT = 3 and ABSENT = 2; expected total was 5.

Source method behaviour:
```java
int presentDays = 0;
int absentDays = 0;

for (Attendance record : records) {
    if (record.getEmployeeId() == employeeId) {
        if (record.getStatus() == AttendanceStatus.PRESENT) {
            presentDays++;
        } else if (record.getStatus() == AttendanceStatus.ABSENT) {
            absentDays++;
        }
    }
}
System.out.println("Employee ID: " + employeeId);
System.out.println("Present Days: " + presentDays);
System.out.println("Absent Days: " + absentDays);
System.out.println("Total Days: " + (presentDays + absentDays));
```

Java enum values can be compared using `==`.

## Main Integration — Verified Output

Three records were created for employee 101 on 2026-11-20, 2026-11-21, and 2026-11-22, with statuses PRESENT, ABSENT, PRESENT.

Submitted integration output:
```text
Employee ID: 101
Present Days: 2
Absent Days: 1
Total Days: 3
```

<badge>Phase 5 completed in source</badge>

## Final Design Review Recorded in the PDF

| Principle | Source review |
|---|---|
| SRP | Attendance and AttendanceService have separate responsibilities. |
| OCP | LEAVE could be added as a future status. |
| LSP | No inheritance-based substitution is used in this design. |
| ISP | No unnecessary large interface was introduced in the current design. |
| DIP | AttendanceService still uses the concrete Attendance model; abstraction was noted as a possible future improvement. |

## Separate Follow-on Work (not part of the completed PDF phase)
- [ ] Add LEAVE to AttendanceStatus.
- [ ] Add a leaveDays counter and update total-day calculation.
- [ ] Complete the separately planned Attendance interface / ISP exercise (Lesson 8).
  
The source conversation declares the original Phase 5 complete. These follow-on enhancements remain pending and must not be mistaken for source-completed work.
