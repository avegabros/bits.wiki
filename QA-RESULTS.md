#   ADMIN TESTING RESULTS
<details>
<summary><strong>FOR TESTING</strong></summary>
 TEST CASES 

 *  Admin Login
 *  Admin Login and Enter Wrong Password
 *  Admin Login And Enter Wrong Email
 *  Admin Log out
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 * Login
 * Login
 * Login
 * Logout
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I enter my valid username and password
 * I enter my valid username and incorrect password
 * I enter my valid username and incorrect password
 * I click the log out button

THEN

 * I can login successfully
 * I cannot login 
 * I cannot login 
 * I can logout successfully

AND

 * Direct to admin dashboard
 * An error message displays indicating an invalid credential
 * An error message displays indicating an invalid credential
 * It will automatically display the login page

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
</details>

### SUBSYSTEM
<details>
<summary><strong>TEST CASES</strong></summary> 

 *  Dashboard
 *  Attendance
 *  Adjustments 
 *  Employees
 *  Shifts
 *  holiday
 *  Organization 
 *  Devices
 *  Reports
 *  Administration
 *  Account settings
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Dashboard
 *  Attendance
 *  Adjustments 
 *  Employees
 *  Shifts
 *  holiday
 *  Organization 
 *  Devices
 *  Reports
 *  Administration
 *  Account settings
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 *  I go to Dashboard
 *  I go to Attendance
 *  I go to Approval queue 
 *  I go to Employees
 *  I go to Shifts
 *  I go to holiday
 *  I go to Organization 
 *  I go to Devices
 *  I go to Reports
 *  I go to Adjustment Logs

THEN

 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details
 * I can see the details

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * 
 * Pass
 * Pass
 * Pass
 * Pass
</details>

### ATTENDANCE
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Calendar 
 * Export Attendance
 * Companies
 * Search bar
 * Branches
 * Departments
 * Status
 * Attendance logs
</details>