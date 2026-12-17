# Lesson 9 — Constructor Validation & Defensive Copy

**Phase:** 6 — Notification System  
**Status:** ✅ Passed — 10/10

## Objective
Reject invalid notification dependencies at construction time and protect the service's internal collection.

## Three Required Validations

1. The supplied list must not be null.
2. The list must not be empty.
3. The list must not contain a null Notification element.

## Complete Constructor
```java
public NotificationService(List<Notification> notifications) {
    if (notifications == null || notifications.isEmpty()) {
        throw new IllegalArgumentException(
            "At least one notification channel is required"
        );
    }

    if (notifications.contains(null)) {
        throw new IllegalArgumentException(
            "Notification cannot be null"
        );
    }

    this.notifications = new ArrayList<>(notifications);
}
```

Required imports:
```java
import java.util.ArrayList;
import java.util.List;
```

Declare the field consistently:
```java
private List<Notification> notifications;
```

## Why Use ||?

`notifications == null || notifications.isEmpty()` means reject when either condition is true:
- null reference: no list object exists.
- empty list: list exists but contains zero elements.

This condition does not check whether an element inside the list is null. That is why `notifications.contains(null)` is a separate validation.

The learner correctly selected `||` (9/10); the misconception about null list elements was corrected. The submitted constructor with all three checks was then accepted with **10/10**.

## Defensive Copy

`new ArrayList<>(notifications)` creates a separate list for the service. Later changes to the caller's original list do not directly alter the service's internal collection.

## Important Distinction

| Input | Expected result |
|---|---|
| `null` list | IllegalArgumentException |
| Empty list | IllegalArgumentException |
| List containing null | IllegalArgumentException |
| Non-empty list of valid channels | Accepted |

## Learning Outcome
Validate dependencies at the boundary and keep the service's internal list independent from caller-owned collection changes.
