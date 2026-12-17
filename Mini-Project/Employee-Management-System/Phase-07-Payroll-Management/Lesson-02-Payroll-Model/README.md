# Lesson 2 — Payroll Model

**Phase:** 7 — Payroll Management  
**Status:** 🟡 Reviewed — 9/10; corrections recorded

## Objective
Represent one generated payroll record independently from the Employee object.

## Model Fields
```java
private int employeeId;
private double salary;
private LocalDate payrollDate;
```

The learner selected these three fields rather than storing only salary or the complete Employee object. They are sufficient to identify the employee, amount processed, and date of payroll generation.

## Constructor Requirements
- Accept employeeId, salary, and payrollDate.
- employeeId must be positive.
- salary cannot be negative.
- payrollDate cannot be null.
- Throw IllegalArgumentException when invalid input is supplied.
- Provide getters for all three fields.
- Import `java.time.LocalDate`.

## Corrected Implementation
```java
import java.time.LocalDate;

public class Payroll {
    private int employeeId;
    private double salary;
    private LocalDate payrollDate;

    public Payroll(int employeeId, double salary,
                   LocalDate payrollDate) {
        if (employeeId <= 0 || salary < 0 || payrollDate == null) {
            throw new IllegalArgumentException("Invalid input field");
        }

        this.employeeId = employeeId;
        this.salary = salary;
        this.payrollDate = payrollDate;
    }

    public int getEmployeeId() {
        return employeeId;
    }

    public double getSalary() {
        return salary;
    }

    public LocalDate getPayrollDate() {
        return payrollDate;
    }
}
```

## Learner Code Review

The submitted constructor and encapsulation were mostly correct. Review score: **9/10**.

Corrections:
1. `employeeId < 0` was insufficient because zero is not positive. Use `employeeId <= 0`.
2. Getter return type typo `LoaclDate` must be `LocalDate`.
3. Add `import java.time.LocalDate;`.

## Encapsulation
Fields are private and getters are public:
- Internal data is protected.
- External classes can read values through getters.
- Direct field modification is not exposed.

## Learning Outcome
A Payroll object is a focused record containing employee ID, salary, and payroll date, with validation at construction time.
