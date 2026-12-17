# Phase 7 — Payroll Management

**Status:** 🔄 In Progress  
**Source coverage:** Lessons 1–8 reviewed and integrated; Lesson 9 task pending; Lesson 10 bonus/deductions remains a planned extension.

## Phase Goal
Generate payroll records by reusing SalaryCalculator, keep payroll separate from employee CRUD, prevent duplicate monthly payroll, handle expected errors, and send a notification only after payroll is successfully generated and stored.

## Lesson Index

| Lesson | Topic | Source-derived coverage | Evidence |
|---|---|---|---|
| [Lesson 1 — Payroll SRP Design](Lesson-01-Payroll-SRP-Design/README.md) | Responsibility separation | EmployeeService handles employee CRUD; SalaryCalculator calculates; PayrollService manages payroll. | Correct; 10/10 |
| [Lesson 2 — Payroll Model](Lesson-02-Payroll-Model/README.md) | Payroll record | employeeId, salary, LocalDate payrollDate; constructor/getters/validation. | Reviewed; 9/10 with corrections |
| [Lesson 3 — PayrollService Design](Lesson-03-PayrollService-Design/README.md) | Service and DI | Inject SalaryCalculator and store List<Payroll>. | Correct; 10/10 |
| [Lesson 4 — Generate Payroll](Lesson-04-Generate-Payroll/README.md) | Payroll workflow | Validate employee, calculate, create record, store, return. | Solution walkthrough |
| [Lesson 5 — Display Payroll Records](Lesson-05-Display-Payroll-Records/README.md) | Display records | Empty-state message or loop displaying ID, salary, date. | Solution walkthrough |
| [Lesson 6 — Main Integration](Lesson-06-Main-Integration/README.md) | End-to-end integration | Generate payroll for permanent, contract, intern employees. | Submitted output passed |
| [Lesson 7 — Duplicate Payroll Prevention](Lesson-07-Duplicate-Payroll-Prevention/README.md) | Monthly uniqueness | Match employee ID and YearMonth; reject duplicate. | Exception observed as expected |
| [Lesson 8 — Exception Handling](Lesson-08-Exception-Handling/README.md) | try-catch | Catch IllegalArgumentException in Main and continue displaying existing record. | Output confirmed |
| [Lesson 9 — Payroll & Notification Integration](Lesson-09-Payroll-Notification-Integration/README.md) | Constructor DI + workflow | Inject NotificationService and notify only after successful payroll storage. | Task pending at PDF end |
| [Lesson 10 — Bonus & Deductions](Lesson-10-Bonus-and-Deductions/README.md) | Net pay | `netPay = baseSalary + bonus - deductions`. | Planned; not taught in this PDF |

## 1. Responsibility Design (Lesson 1)

The learner correctly rejected adding payroll generation to EmployeeService (10/10).

| Class | Responsibility |
|---|---|
| EmployeeService | Add, delete, and search employee records |
| SalaryCalculator | Calculate employee salary |
| PayrollService | Generate and manage payroll |

Payroll workflow described in the source:
1. Retrieve employee details.
2. Ask SalaryCalculator to calculate salary.
3. Create a Payroll record.
4. Display the result.

## 2. Payroll Model (Lesson 2)

The source selected **employeeId, salary, payrollDate** rather than storing only salary or the entire Employee object. These three values identify and track the generated record.

Fields:
```java
private int employeeId;
private double salary;
private LocalDate payrollDate;
```

Requirements:
- Constructor accepts all three values.
- Provide getters for all fields.
- employeeId must be positive (reject `<= 0`).
- salary cannot be negative.
- payrollDate cannot be null.
- Import `java.time.LocalDate`.
- Throw IllegalArgumentException for invalid data.

Review of submitted code: logic scored 9/10. Corrections were employeeId `< 0` → `<= 0`, misspelled `LoaclDate` → `LocalDate`, and add the LocalDate import. The corrected model was provided in the source conversation.

## 3. PayrollService Design (Lesson 3)

The learner selected the existing SalaryCalculator (10/10), avoiding duplicate salary logic.

Source structure:
```java
private SalaryCalculator salaryCalculator;
private List<Payroll> payrollRecords;

public PayrollService(SalaryCalculator salaryCalculator) {
    this.salaryCalculator = salaryCalculator;
    this.payrollRecords = new ArrayList<>();
}
```

Constructor DI keeps PayrollService from creating its own calculator. PayrollService coordinates payroll; SalaryCalculator calculates the salary.

## 4. Generate Payroll (Lesson 4)

Method signature: `public Payroll generatePayroll(Employee employee)`

Source-described sequence:
1. Reject null employee with IllegalArgumentException.
2. Calculate salary using `salaryCalculator.calculate(employee)`.
3. Get the date using `LocalDate.now()`.
4. Create Payroll with employee ID, salary, and date.
5. Add the record to payrollRecords.
6. Return the Payroll object.

The PDF included a line-by-line solution walkthrough; it did not include an independent submitted implementation for this lesson.

## 5. Display Payroll Records (Lesson 5)

Method: `displayPayrollRecords()`

- If `payrollRecords.isEmpty()`, print `No payroll records found!` and return.
- Otherwise loop over Payroll records.
- Print Employee ID, Salary, and Payroll Date.
- A separator line was printed between records.

This was a solution walkthrough in the source.

## 6. Main Integration (Lesson 6)

The source created a SalaryCalculator, injected it into PayrollService, created PermanentEmployee, ContractEmployee, and InternEmployee instances, generated payroll for each, and displayed all records.

Submitted output:
```text
Employee ID: 101
Salary: 30000.0
Payroll Date: 2026-11-24
----------------------
Employee ID: 102
Salary: 32000.0
Payroll Date: 2026-11-24
----------------------
Employee ID: 103
Salary: 10000.0
Payroll Date: 2026-11-24
----------------------
```

Integration was accepted. Salary values match the Phase 4 calculation examples.

## 7. Duplicate Payroll Prevention (Lesson 7)

Business rule: one employee can have only one payroll record in a calendar month.

Check both:
1. Same employee ID.
2. Same payroll year and month.

The source used `YearMonth.now()` and `YearMonth.from(record.getPayrollDate())`. Import `java.time.YearMonth`.

If both conditions match, throw:
```java
throw new IllegalArgumentException(
    "Payroll already generated for this employee this month!"
);
```

Expected behaviour: first payroll for Rahul (101) is accepted; second attempt in the same month is rejected; Priya (102) is accepted; Rahul can be processed again in a later month.

The learner submitted the expected IllegalArgumentException on the second attempt. The source marked duplicate prevention as working.

## 8. Exception Handling (Lesson 8)

The source wrapped the payroll call in try-catch:
```java
try {
    payrollService.generatePayroll(e1);
    System.out.println("Payroll generated successfully!");
} catch (IllegalArgumentException e) {
    System.out.println("Error: " + e.getMessage());
}
```

Submitted output showed the duplicate error handled, followed by the existing payroll record. The program did not terminate abruptly, and the duplicate was not added.

## 9. Payroll + Notification Integration (Lesson 9 — Pending)

The PDF ends by specifying the integration design and assigning an implementation task. No learner integration output is present yet.

Design:
- Add a `NotificationService` field to PayrollService.
- Inject NotificationService through the PayrollService constructor alongside SalaryCalculator.
- Do not instantiate NotificationService inside PayrollService.
- Keep duplicate validation before payroll creation.
- Calculate salary, create Payroll, add it to payrollRecords, then notify.
- Return the Payroll object.

Notification must happen only after the record has been successfully created and stored:
```java
payrollRecords.add(payroll);

notificationService.notifyEmployee(
    "Payroll generated! Salary: " + salary
);

return payroll;
```

Main setup in the PDF builds a `List<Notification>` containing EmailNotification and SMSNotification, creates NotificationService with that list, and injects it into PayrollService.

Acceptance criteria:
- First payroll generation → one payroll record + notification.
- Duplicate attempt → error; no second notification.
- Display records → only one record for that employee/month.

**Pending:** run this integration and submit the output. After that, complete the Phase 7 final SOLID review.

## 10. Bonus & Deductions (Lesson 10 — Planned Extension)

This lesson is present in the existing project roadmap but is not taught in the uploaded 59-page PDF. Keep it marked planned; do not claim it was completed from this source.

Target formula:
`netPay = baseSalary + bonus - deductions`

## Remaining Work
- [ ] Complete Lesson 9 payroll-notification integration and share output.
- [ ] Complete the Phase 7 final SOLID review.
- [ ] Implement Lesson 10 bonus/deductions as a separate planned extension.
