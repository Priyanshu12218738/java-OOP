# Lesson 7 — Duplicate Payroll Prevention

**Phase:** 7 — Payroll Management  
**Status:** ✅ Verified

## Objective
Prevent more than one payroll record for the same employee in the same calendar month.

## Business Rule
Two conditions must both match:
1. Employee ID is the same.
2. Payroll year and month are the same.

The exact day is not important. Use `YearMonth` to compare month and year.

## Validation Logic
Place this check inside generatePayroll before creating/storing the next payroll:
```java
YearMonth currentMonth = YearMonth.now();

for (Payroll record : payrollRecords) {
    if (record.getEmployeeId() == employee.getEmployeeId()
            && YearMonth.from(record.getPayrollDate()).equals(currentMonth)) {
        throw new IllegalArgumentException(
            "Payroll already generated for this employee this month!"
        );
    }
}
```

Import:
```java
import java.time.YearMonth;
```

## Expected Behaviour

| Employee | Attempt | Result |
|---|---|---|
| Rahul (101) | First time in month | Accepted |
| Rahul (101) | Second time in same month | Rejected |
| Priya (102) | First time in month | Accepted |
| Rahul (101) | Next month | Accepted |

## Verification Evidence
The learner submitted the expected exception for the second payroll attempt:
```text
java.lang.IllegalArgumentException:
Payroll already generated for this employee this month!
```

The exception was accepted as proof that duplicate prevention was working. The next lesson adds try-catch so the application can handle this expected business-rule failure without terminating.

## Learning Outcome
Monthly uniqueness is determined by (employeeId, YearMonth), not by exact payroll date.
