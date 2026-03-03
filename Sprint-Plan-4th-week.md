**1. Branch Module**
**Biometric Tab per Branch**

Each branch must have its own Biometric Tab.

Biometric records must be filtered by branch.

Authorized Admin and HR users should be able to switch between branches when viewing reports.

Data must be isolated per branch.

**2. Shift Configuration**
**Supported Shifts**

Morning Shift

Night Shift

Attendance Record Requirements

Each attendance record must include:

Date

Time In

Time Out

Shift Type (Morning/Night)

⚠️ Attendance must not record time only. It must always store complete date + time.

**3. Attendance and Reporting Fixes**
3.1 Fix Inaccurate Reports (Admin & HR Pages)

Reports must:

Accurately compute:

Present

Late

Absent

Avoid duplicate logs.

Correctly reflect check-in and check-out times.

Use backend validation for calculations (not frontend only).

3.2 Recent Logs in Employee Report

When viewing a specific employee:

Logs must be sorted by Most Recent First (Descending Order).

Example logic:

ORDER BY date DESC, checkIn DESC
3.3 Daily Attendance by Department

Add a Daily Attendance Summary per Department.

Required Summary Data:

Total Employees

Total Present

Total Late

Total Absent

Filters:

Date

Branch

Department

3.4 Absences in Reports

Absences must:

Automatically appear if no attendance record exists for that employee on a specific date.

Be included in:

Daily Reports

Monthly Reports

Excel Export

**4. Late Calculation Enhancement**

Late computation must include:

Hours

Minutes

Example:

Shift Start: 8:00 AM
Employee Check-in: 8:17 AM

Late = 0 hours and 17 minutes

Storage Logic:

Store late value in total minutes.

Display format:

0 hr 17 min

**5. Remove Leave Feature (HR Module)**

Remove Leave Management from HR module.

System should focus only on:

Check-In

Check-Out

Late

Absent

**6. Excel Export Requirements**

Exported Excel must match exactly what is displayed in the system report.

Required Columns:

Employee Name

Branch

Department

Date

Time In

Time Out

Shift

Late (Hours & Minutes)

Status (Present / Late / Absent)

No discrepancies between system report and Excel output.

**7. Storage and Authentication**
**Session Handling**

Do NOT use Local Storage.

Use Cookies for authentication/session handling.

Security Requirements:

Sessions must expire properly.

Use secure cookies.

Use HttpOnly flag if supported.

**8. Prisma Database Updates**
Attendance Model Required Fields
checkIn
checkOut
checkIn_updatedAt
checkOut_updatedAt
shiftType
date
lateMinutes
status
branchId
departmentId
Behavior Rules

checkIn_updatedAt updates only when check-in is modified.

checkOut_updatedAt updates only when check-out is modified.

Implement audit tracking for edited records.

Prevent duplicate attendance per employee per date.

**Summary of System Improvements**

* Branch-based biometric tab

* Proper shift tracking with full date

* Accurate Admin and HR reports

* Recent logs sorted descending

* Daily attendance summary by department

* Absences included in reports

* Late calculation with hours and minutes

* Excel export mirrors system report

* Secure cookie-based authentication

* Prisma database updated for tracking check-in and check-out changes