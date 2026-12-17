# Lesson 9 — Payroll & Notification Integration

**Phase:** 7 — Payroll Management  
**Status:** 🔄 Task pending — PDF ends at the implementation assignment

## Objective
Send a salary notification only after payroll has been successfully generated and stored.

## Design Question
The source asked whether NotificationService should be created directly inside PayrollService or supplied through constructor injection. The design shown in the PDF uses **constructor Dependency Injection**.

## Step 1 — Inject NotificationService

PayrollService should hold both dependencies:
```java
private SalaryCalculator salaryCalculator;
private NotificationService notificationService;
private List<Payroll> payrollRecords;

public PayrollService(SalaryCalculator salaryCalculator,
                      NotificationService notificationService) {
    this.salaryCalculator = salaryCalculator;
    this.notificationService = notificationService;
    this.payrollRecords = new ArrayList<>();
}
```

Do not call `new NotificationService()` inside PayrollService.

## Step 2 — Update generatePayroll()

Required order:
1. Validate employee.
2. Check duplicate employee/month before continuing.
3. Calculate salary through SalaryCalculator.
4. Create the Payroll record with employee ID, salary, and LocalDate.now().
5. Add the payroll record to payrollRecords.
6. Send the notification only after successful storage.
7. Return the Payroll object.

Source notification step:
```java
payrollRecords.add(payroll);

// Send notification only after successful payroll creation
notificationService.notifyEmployee(
    "Payroll generated! Salary: " + salary
);

return payroll;
```

The duplicate validation must remain before this code. If a duplicate is detected, an exception is thrown and the notification line is never reached.

## Step 3 — Main.java Dependency Setup

The PDF demonstrates Email and SMS channels:
```java
SalaryCalculator calculator = new SalaryCalculator();

List<Notification> channels = new ArrayList<>();
channels.add(new EmailNotification());
channels.add(new SMSNotification());

NotificationService notificationService =
    new NotificationService(channels);

PayrollService payrollService =
    new PayrollService(calculator, notificationService);
```

## Acceptance Criteria

| Scenario | Expected result |
|---|---|
| First payroll generation | Payroll record stored and notification sent |
| Duplicate payroll generation | Error message; no notification sent |
| Display payroll records | Only one record for that employee/month |

## Your Task
Run the integration in your project and submit the console output. The source PDF ends here and does not contain your implementation output or final Phase 7 SOLID review.

## Current Progress
- [ ] Update PayrollService constructor with NotificationService.
- [ ] Inject the notification service from Main.
- [ ] Send notification only after payrollRecords.add(payroll).
- [ ] Verify successful payroll sends a notification.
- [ ] Verify duplicate payroll sends no second notification.
- [ ] Share integration output for review.
- [ ] Complete final Phase 7 SOLID review.

**Do not mark this lesson or Phase 7 complete until the integration output and final review are recorded.**
