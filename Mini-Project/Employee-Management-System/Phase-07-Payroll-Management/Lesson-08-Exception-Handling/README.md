# Lesson 8 — Payroll Exception Handling

**Phase:** 7 — Payroll Management  
**Status:** ✅ Output passed

## Objective
Handle expected payroll-generation failures without terminating the application.

## Why try-catch Is Needed
The duplicate-payroll rule correctly throws IllegalArgumentException when the same employee's payroll is generated twice in the same month. In an application, this expected error should be handled and presented clearly.

## Main.java Example
```java
try {
    payrollService.generatePayroll(e1);
    System.out.println("Payroll generated successfully!");
} catch (IllegalArgumentException e) {
    System.out.println("Error: " + e.getMessage());
}
```

Expected duplicate-attempt output:
```text
Error: Payroll already generated for this employee this month!
```

## Submitted Output Review
The learner submitted:
- Duplicate payroll error message displayed.
- Existing payroll record still displayed.
- No second record was created.
- Application continued rather than terminating abruptly.

The result was accepted. Duplicate validation remained effective and the catch block handled the expected exception.

## Design Notes
- Catch the expected exception at the layer that can respond meaningfully.
- Do not silently swallow the exception.
- Do not use broad exception handling without a clear reason.
- Keep the business rule in PayrollService; Main handles the user-facing response.

## Learning Outcome
An expected business-rule exception can be reported cleanly while preserving the existing valid payroll record.
