# Biometric Integrated Timekeeping System

The Biometric Integrated Timekeeping System is designed to automate and secure the process of employee timekeeping using biometric authentication.  
It ensures accurate attendance records, reduces manual errors, and provides HR and management with reliable data for reporting and monitoring.

---

## Table of Contents

1. [Goals](Goals)
2. [Non-Goals](Non-Goals)
3. [User Roles](User-Roles)
4. [Use Cases](Use-Cases)
5. [System Environment](System-Environment)
6. [Technologies](Technologies)
7. [Sprint Plan](Sprint-Plan)
8. [Risks](Risks)
---

## Key Features
- Biometric time-in and time-out for employees
- Accurate and secure attendance records
- User roles for Admin, HR, and Employee
- Attendance report generation for HR and management
- Manual correction of attendance by HR when necessary

This system is intended to streamline the timekeeping process and improve operational efficiency for the organization.


FOR MORE INFORMATION:

[PROJECTBITS.pptx](https://github.com/user-attachments/files/24873156/PROJECTBITS.pptx)

## Use Case Diagram (PlantUML Source)

```plantuml
@startuml
left to right direction

actor Employee
actor "HR Staff" as HR
actor Admin

rectangle "Biometric Integrated Timekeeping System" {

  Employee -- (Record Time-In)
  Employee -- (Record Time-Out)
  Employee -- (View Attendance History)

  (Record Time-In) .> (Authenticate via Biometric) : <<include>>
  (Record Time-Out) .> (Authenticate via Biometric) : <<include>>

  HR -- (View Attendance Records)
  HR -- (Generate Attendance Reports)
  HR -- (Manage Employee Profiles)

  Admin -- (Manage User Accounts)
  Admin -- (Assign Roles)
  Admin -- (View All Attendance Records)
}
@enduml


📌 This:
- Shows **PlantUML source**
- Proves modeling was done properly
- Is totally acceptable for supervisors

---

### 🟢 Step 3: Add the rendered image

1. Generate the diagram at 👉 https://plantuml.com/plantuml  
2. Download it as **PNG**
3. Upload the image to the Wiki page (drag & drop)

Then embed it:

```markdown
## Rendered Diagram

![Use Case Diagram](Use-Case-Diagram.png)



