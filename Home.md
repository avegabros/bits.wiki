# Biometric Integrated Timekeeping System

The Biometric Integrated Timekeeping System is designed to automate and secure the process of employee timekeeping using biometric authentication.  
It ensures accurate attendance records, reduces manual errors, and provides HR and management with reliable data for reporting and monitoring.

---

```plantuml
@startuml
Bob -> Alice : hello
@enduml
```

```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    Alice-)John: See you later!
```




## Table of Contents

1. [Goals](Goals)
2. [Non-Goals](Non-Goals)
3. [User Roles](User-Roles)
4. [Use Cases](Use-Cases)
5. [System Environment](System-Environment)
6. [Technologies](Technologies)
7. [Sprint Plan](Sprint-Plan)
8. [Risks](Risks)
9. [QA Checklist](QA-Checklist)
10. [Problems Encountered](Problems-Encountered)
11. [Possible Solutions](Possible-Solutions)
---

## SPRINT MEETING SCHEDULES
- FEBRUARY 7 , 2026
- FEBRUARY 24 , 2026
- MARCH 12 , 2026
- MARCH 28 , 2026

## Key Features
- Biometric time-in and time-out for employees
- Accurate and secure attendance records
- User roles for Admin, HR, and Employee
- Attendance report generation for HR and management
- Manual correction of attendance by HR when necessary

This system is intended to streamline the timekeeping process and improve operational efficiency for the organization.


FOR MORE INFORMATION:

[PROJECTBITS.pptx](https://github.com/user-attachments/files/24873156/PROJECTBITS.pptx)


```mermaid
%% Use Case Diagram for Biometric Timekeeping System
%% Copy this into GitHub Wiki directly
%% Mermaid supports 'usecaseDiagram'

%% Mermaid doesn't have official use case syntax, we use graph TD

graph TD
    %% Actors
    Employee(Employee)
    HR("HR Staff")
    Admin(Admin)

    %% Use Cases
    TI("Record Time-In")
    TO("Record Time-Out")
    VA("View Attendance History")
    
    HRVR("View Attendance Records")
    HRGR("Generate Attendance Reports")
    HRMP("Manage Employee Profiles")
    
    AMU("Manage User Accounts")
    AR("Assign Roles")
    AVR("View All Attendance Records")

    %% Associations
    Employee --> TI
    Employee --> TO
    Employee --> VA

    HR --> HRVR
    HR --> HRGR
    HR --> HRMP

    Admin --> AMU
    Admin --> AR
    Admin --> AVR
```
![Use Case Diagram](https://www.plantuml.com/plantuml/svg/TP2zKWCn38HxFuNeae8Nk1Ga_3130pCG2afXAud0bczicP2t9yxTd3CCkBEq--tQowoOj0HlBdH7WG03Rz4egoUu2xsF1o9OgP8u54jmx-FUc9FBT2yM1Tuv1jB45XmgBWnlO7OzpRxGixkQmv4kC7kZF3S0tQhKkx959Q0nPc4CG7Mlh7AKoRJcG9SFKetZtYT2Tm0zBXom_CRNqptJ1ra5Lte_n6Z5i2nE0lAPOFOOp-Gs9jT4u_YrTzMBxGDyt8u8SRmnPcGDBP-AjfhhWGNqpLdpFoLRQYmwnTwWjyNNv7rCdonRsCMIyb_TsrCRfTMRQfwRkbkI0w2rb8_8GP0rzcP9uahmFm00)

![Use Case Diagram](https://www.plantuml.com/plantuml/svg/PP2zJWCn48JxVOgbkxo2Kv1826YWE0GIfHLFWf5lrzYRtEkp5uaVwKhFzytOygvRR7QU2jtO1oPmdF8facKhuCUHzsQG5EK0VeeIJww8yNtHcUXQfV2MCNFyyneEsbBVKXXnMPWVFREiukphZ6uEyv67VQrDB_X9RpViRn0Utj4tn1nUQug6zVQMK3fuUDQhDkBJv_zTurnIFb9uGLb8GzLcND6oUZayGD1MoulZy4vdAHhJRz9DA-tSMtxf6m00)

![Use Case Diagram](https://www.plantuml.com/plantuml/svg/NP0nRiCm34LtdeBTd2lOGsEqw9QfI7TM-d44o98XqZLy-yesWW3PAF2_zmMUrQJOF4Pwipj6i8nX4B9W4TpxCII-AWfV9CbGzyduA-Q5QEUexPs3AikUzABttop5TzH-8y8PpniipkKvMKVXnatlBEJ4javuFt4jJTny58ZXHCpjCNB2yiBMNQyQXiGbHtI4gDXyrya_s6CyE0-J47NdBjc7sxfpN944UFZ3mCqdfFxex-5uFb_waQg4sf-0XNLLmyW5BXTVEzJoHEUQs0xv3m00)

