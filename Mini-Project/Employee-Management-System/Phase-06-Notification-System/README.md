# Phase 6 — Notification System

**Status:** ✅ Completed in the uploaded conversation

## Phase Goal
Send employee notifications through interchangeable channels. Keep notification responsibilities outside Employee, depend on the Notification abstraction, and inject one or more channels through constructors.

## Lesson Index

| Lesson | Topic | Source-derived coverage | Evidence |
|---|---|---|---|
| [Lesson 1 — Notification Interface](Lesson-01-Notification-Interface/README.md) | Interface and SRP | Employee manages employee data; notification sending is a separate responsibility. | Correct answer; 10/10 |
| [Lesson 2 — Email and SMS](Lesson-02-Email-and-SMS/README.md) | Channel implementations | EmailNotification and SMSNotification implement Notification. | Implementations explained |
| [Lesson 3 — WhatsApp & OCP](Lesson-03-WhatsApp-OCP/README.md) | Add WhatsApp | New implementation without changing existing channel classes. | Code reviewed; spelling corrections |
| [Lesson 4 — NotificationService & DIP](Lesson-04-NotificationService-DIP/README.md) | Abstraction dependency | Service receives Notification through constructor. | Correct answer; 10/10 |
| [Lesson 5 — Understanding DI](Lesson-05-Understanding-DI/README.md) | Composition root | Main creates and injects dependency; service receives and uses it. | Misconception corrected |
| [Lesson 6 — OCP Practical Challenge](Lesson-06-OCP-Practical-Challenge/README.md) | PushNotification | Add a new implementation and inject it without service changes. | Correct; 10/10 |
| [Lesson 7 — Multiple Channels](Lesson-07-Multiple-Notification-Channels/README.md) | List of channels | Constructor accepts List<Notification>; service iterates through it. | Correct choice; 10/10 |
| [Lesson 8 — Empty List Behaviour](Lesson-08-Empty-List-Behaviour/README.md) | Empty vs null | Empty list runs zero loop iterations; null reference causes NPE on iteration. | Concept correction explained |
| [Lesson 9 — Constructor Validation](Lesson-09-Constructor-Validation/README.md) | Validation and defensive copy | Reject null/empty list and null elements; copy collection defensively. | Constructor passed; 10/10 |
| [Lesson 10 — Integration & SOLID Review](Lesson-10-Integration-and-SOLID-Review/README.md) | Integration | Verify Email, SMS, WhatsApp and review all SOLID principles. | Output passed; phase complete |

## 1. Why Notification Is Separate from Employee

The design question asked whether Employee should contain `sendEmail()` and `sendSMS()`. The learner answered **No**, correctly identifying SRP.

Employee is responsible for employee data (ID, name, email, department). Sending email/SMS belongs to a separate notification responsibility.

## 2. Common Interface and Channel Implementations

Source interface:
```java
public interface Notification {
    void send(String message);
}
```

Email implementation:
```java
public class EmailNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Sending Email: " + message);
    }
}
```

SMS implementation:
```java
public class SMSNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Sending SMS: " + message);
    }
}
```

WhatsApp implementation:
```java
public class WhatsAppNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Sending WhatsApp: " + message);
    }
}
```

The submitted WhatsApp code had spelling errors in the class name, `implements`, and output label. The design was correct and the corrected spelling was recorded. OCP: add the new class without modifying EmailNotification or SMSNotification.

## 3. NotificationService and DIP

The PDF first showed a tightly coupled design that directly created EmailNotification. That design would need modification to support SMS or WhatsApp.

The learner selected **Notification interface** as the dependency and explained constructor DI correctly (10/10).

Source design:
```java
public class NotificationService {
    private Notification notification;

    public NotificationService(Notification notification) {
        this.notification = notification;
    }

    public void notifyEmployee(String message) {
        notification.send(message);
    }
}
```

For a single channel, Main creates Email/SMS/WhatsApp objects and passes each into a NotificationService constructor. The expected output showed:
```text
Sending Email: Salary credited!
Sending SMS: Attendance marked!
Sending WhatsApp: Welcome!
```

## 4. Who Performs Dependency Injection?

For:
```java
NotificationService service =
    new NotificationService(new EmailNotification());
```

The correct answer was **Main class**:
1. Main creates the concrete EmailNotification object.
2. Main passes it into the NotificationService constructor.
3. NotificationService receives and uses the dependency.

NotificationService does not inject its own dependency. Main is the composition root in this example.

The PushNotification challenge was also answered correctly: implement Notification and inject the new object from Main; NotificationService does not need a new condition (10/10).

## 5. Multiple Notification Channels

When the requirement changed to send Email, SMS, and WhatsApp together, the learner selected `List<Notification>` rather than three concrete parameters. Choice scored 10/10. The correction recorded in the PDF: the primary benefits are DIP, OCP, and flexibility—not ISP merely because a List is used.

Service design:
```java
public class NotificationService {
    private List<Notification> notifications;

    public NotificationService(List<Notification> notifications) {
        this.notifications = notifications;
    }

    public void notifyEmployee(String message) {
        for (Notification notification : notifications) {
            notification.send(message);
        }
    }
}
```

Main composition:
```java
List<Notification> channels = Arrays.asList(
    new EmailNotification(),
    new SMSNotification(),
    new WhatsAppNotification()
);
NotificationService service = new NotificationService(channels);
service.notifyEmployee("Salary credited!");
```

Expected output:
```text
Sending Email: Salary credited!
Sending SMS: Salary credited!
Sending WhatsApp: Salary credited!
```

## 6. Empty List, Null List, and Null Elements

The learner initially chose NullPointerException for an empty list. The correction explained:
- Empty `new ArrayList<>()`: list exists with zero elements; enhanced for loop runs zero times; no notification is sent and no exception is thrown.
- Null list: no collection object exists; iterating it causes NullPointerException.
- List containing a null element: calling `send()` on that element causes NullPointerException.

## 7. Constructor Validation and Defensive Copy

The source constructor validates three separate cases:
```java
if (notifications == null || notifications.isEmpty()) {
    throw new IllegalArgumentException(
        "At least one notification channel is required"
    );
}
if (notifications.contains(null)) {
    throw new IllegalArgumentException("Notification cannot be null");
}
this.notifications = new ArrayList<>(notifications);
```

The first condition uses `||`: either a null list or an empty list is invalid. It does **not** check for null elements; that is why the second validation is separate.

The defensive copy prevents later changes to the caller's original list from directly changing the service's internal list. The submitted constructor logic passed 10/10; ensure the field name is consistently declared and used.

## 8. Integration Evidence and Final SOLID Review

Submitted output:
```text
Sending Email: Salary credited!
Sending SMS: Salary credited!
Sending WhatsApp: Salary credited!
```

Final review in the PDF:

| Principle | Result | Reason |
|---|---|---|
| SRP | Pass | Separate notification classes and focused service |
| OCP | Pass | Add new notification implementations |
| LSP | Pass | Implementations substitute the Notification contract |
| ISP | Pass | Notification interface contains only send() |
| DIP | Pass | Service depends on Notification abstraction |

A future improvement mentioned in the source: recipient-specific destination details (email address/phone number). The current scope was declared sufficient and Phase 6 was marked **Completed**.
