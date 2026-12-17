# Lesson 3 — SalaryCalculator Integration & Design Review

**Phase:** 4 — Salary Calculation  
**Status:** ✅ Complete — source conversation marks Phase 4 completed

## Objective
Integrate SalaryCalculator in Main.java, validate null input, and review the design against SOLID principles.

## Main.java Integration

Create one calculator and use it with the Employee abstraction for different employee types:

```java
SalaryCalculator calculator = new SalaryCalculator();

Employee e1 = new PermanentEmployee(
    101, "Rahul", "rahul@gmail.com", "IT", 30000
);
Employee e2 = new ContractEmployee(
    102, "Priya", "priya@gmail.com", "HR", 160, 200
);
Employee e3 = new InternEmployee(
    103, "Aman", "aman@gmail.com", "IT", 10000
);

System.out.println(calculator.calculate(e1));
System.out.println(calculator.calculate(e2));
System.out.println(calculator.calculate(e3));
```

Expected output:
```text
30000.0
32000.0
10000.0
```

## Null Validation

Calling `calculator.calculate(null)` would otherwise cause a NullPointerException when the calculator attempts to call `employee.calculateSalary()`.

The source requires the calculator to reject null explicitly:
```java
public double calculate(Employee employee) {
    if (employee == null) {
        throw new IllegalArgumentException("Employee cannot be null");
    }
    return employee.calculateSalary();
}
```

## SOLID Design Review

1. **SRP:** SalaryCalculator delegates salary calculation through a focused collaborator.
2. **OCP:** Adding a new employee type does not require adding subtype-specific if/else branches to SalaryCalculator.
3. **LSP:** Different Employee implementations can be used through Employee references if they respect the parent contract.
4. **DIP:** SalaryCalculator depends on Employee abstraction rather than concrete employee classes.

## Final Challenge — FreelanceEmployee

New salary rule: `hourlyRate * totalHours`.

The learner correctly answered that a new FreelanceEmployee class should override calculateSalary(); SalaryCalculator should not be modified. Review score: **10/10**.

Example:
```java
public class FreelanceEmployee extends Employee {
    private double hourlyRate;
    private double totalHours;

    public FreelanceEmployee(int employeeId, String name,
            String email, String department,
            double hourlyRate, double totalHours) {
        super(employeeId, name, email, department);
        this.hourlyRate = hourlyRate;
        this.totalHours = totalHours;
    }

    @Override
    public double calculateSalary() {
        return hourlyRate * totalHours;
    }
}
```

Usage:
```java
Employee emp = new FreelanceEmployee(
    104, "Amit", "amit@gmail.com", "Design", 500, 40
);
System.out.println(calculator.calculate(emp));
```

Output: `20000.0`.

## Phase 4 Completion

The source marks Phase 4 **Completed**. Recorded learning outcomes:
- SRP — separate salary calculation responsibility.
- Polymorphism — same calculator method, different employee salary calculations.
- OCP — add FreelanceEmployee without modifying SalaryCalculator.
- Null validation — reject null Employee input.
