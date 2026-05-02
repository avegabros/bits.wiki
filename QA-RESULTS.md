<details>
<summary><strong> ADMIN TESTING RESULTS</strong></summary>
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

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Attendance
 *  Attendance
 *  Attendance
 *  Attendance
 *  Attendance
 *  Attendance
 *  Attendance
 *  Attendance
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

WHEN

 * I clicked the calendar filtered
 * I clicked the export button
 * I clicked the companies tab
 * I clicked the search bar
 * I clicked the branches filtered
 * I clicked the departments filtered
 * I clicked the status filtered
 * I clicked the attendance logs

THEN

 * It filters records based on the selected date or date range
 * It exports the displayed employee attendance
 * It shows the list of companies
 * It displays matching results based on input
 * It filters records by selected branch
 * It filters records by selected department
 * It filters records based on status
 * It shows the attendance records

AND

 * It successfully updates the displayed data according to the chosen dates
 * It successfully download the file in excel format
 * It successfully view all companies
 * It successfully filters the data dynamically as text is entered
 * It successfully display only data related to that branch
 * It shows only relevant department data
 * Updates the list to match the selected status
 * It will shows employee time-in and time-out details

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
</details>

### ADJUSTMENT
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Pending Review
 * History / Audit Trail
 * Search bar
 * Pending  
 * Approved
 * Rejected
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Adjustments
 *  Adjustments
 *  Adjustments
 *  Adjustments
 *  Adjustments
 *  Adjustments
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

WHEN

 * I clicked the pending review button
 * I clicked the history / Audit Trail Button
 * I clicked the search employees
 * I clicked the Pending button
 * I clicked the approved button
 * I clicked the Rejected Button

THEN

 * It shows the pending review adjustments
 * 
 * It shows the employees name
 * It shows all pending records
 * It shows all approved records
 * It shows all rejected records

AND

 * Successfully displays all records that need approval
 * 
 * Filters the list based on the entered keyword
 * It will successfully filters data with pending adjustments only
 * It will successfully displays only already approved adjustments
 * It will successfully displays all rejected adjustments

STATUS

 * Pass
 * 
 * Pass
 * Pass
 * Pass
 * Pass
</details>

### EMPLOYEES
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Export employees
 * Import employees
 * Add employees
 * Employees profile
 * Search employees
 * Branches
 * Departments
 * Shifts
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Employees
 *  Employees
 *  Employees
 *  Employees
 *  Employees
 *  Employees
 *  Employees
 *  Employees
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

WHEN

 * I clicked the export employees
 * I clicked the import employees
 * I clicked the add employees button
 * I clicked the employees profile
 * I clicked the search employees
 * I clicked the branches button
 * I clicked the departments button
 * I clicked the shifts button

THEN

 * I can export the list of employees
 * I can import the list of employees
 * It will show the employee details
 * It displays the selected employee’s profile information
 * I can search the employees name
 * It will show all the employees from other branches
 * It will show all the employees from other departments
 * It will show all the employees shifts

AND

 * It will successfully export employees
 * It will successfully import the employees
 * It will successfully registered new employees
 * It will successfully shows details such as personal data, attendance, and related records
 * It shows the employees name
 * It will successfully view the employees
 * It will successfully view the employees
 * It will successfully view all employees shift

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
</details>

### SHIFTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add new shift
 * Edit shift 
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Shift
 *  Shift
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I clicked the new shift button
 * I clicked the edit shift button

THEN

 * I can add new shift
 * I can edit shift

AND

 * It will create new shift successfully
 * It will save the changes successfully

STATUS

 * Pass
 * Pass
</details>

### HOLIDAYS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add holidays
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Holiday
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account

WHEN

 * I clicked the add holidays button

THEN

 * 

AND

 * 

STATUS

 * 
</details>

### ORGANIZATION
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add new department
 * Add new branch
 * Branches
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Organization
 *  Organization
 *  Organization
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I clicked the add button
 * I clicked the add button
 * I clicked the branches filter

THEN

 * I can add new department
 * I can add new branch
 * It show the list of branches 

AND

 * It will add successfully
 * It will add successfully
 * It will successfully  filtered the branches

STATUS

 * Pass
 * Pass
 * Pass
</details>

### DEVICES
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add device
 * Configure Biometric device
 * Test connection
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Devices
 *  Devices
 *  Devices
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I opened the add device
 * I clicked the configure
 * I clicked the test connection

THEN

 * I add new device for biometric access
 * I can edit the configure device details
 * It shows if the devices is online and responding

AND

 * It will added successfully
 * It will save successfully
 * It will successfully responding

STATUS

 * Pass
 * Pass
 * Pass
</details>

### REPORTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Attendance reports
 * View history
 * Search bar
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Reports
 *  Reports
 *  Reports
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I opened the reports
 * I clicked the view history
 * I clicked the search bar

THEN

 * I set time frame
 * It shows the employee attendance history status
 * I enter employees name 

AND

 * Export the Attendance report
 * It will export successfully

STATUS

 * Pass
 * Pass
</details>

### ADMINISTRATION
<details>
<summary><strong>TEST CASES</strong></summary> 

 * System synchronization
 * Advanced configuration
 * Device status & sync controls
 * Automated time sync
 * Attendance logic settings
 * Device health Monitoring
 * Log buffer maintenance
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 * System settings
 * System settings
 * System settings
 * System settings
 * System settings
 * System settings
 * System settings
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

WHEN

 * I accessed the system synchronization
 * I accessed the advanced configuration
 * I accessed the device status & sync controls
 * I accessed the Automated Time sync 
 * I accessed the attendance logic settings
 * I accessed the device health monitoring
 * I accessed the log buffer maintenance

THEN

 * I can view all details
 * I can view all details
 * I can view all details
 * I can view all details
 * I can view all details
 * I can view all details
 * I can view all details

AND

 * It will view all details
 * It will view all details
 * It will view all details
 * It will view all details
 * It will view all details
 * It will view all details
 * It will view all details

STATUS

 * 
 * 
 * 
 *
 * 
 * 
 * 
</details>

### SYSTEM LOGS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * View logs
 * Search logs
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 * System logs
 * System logs
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I accessed the view logs 
 * I clicked the search logs 

THEN

 * I see all the view logs details
 * I enter employees name 

AND

 * 
 * 
 
STATUS

 * Pass
 * Pass
</details>

### USER ACCOUNTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add user
 * Edit user account
 * Filtered roles
 * Filtered status
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  User Accounts
 *  User Accounts
 *  User Accounts
 *  User Accounts
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I accessed the add new user
 * I accessed the edit user 
 * I clicked the filtered role button
 * I clicked the filtered status button

THEN

 * I enter new user information
 * I edit the information of user
 * I can see the employees inside the specified role
 * I can see the employees inside the active&inactive status

AND

 * It will created successfully
 * It will change successfully
 * It will view the employees on specified role successfully

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
</details>

### ACCOUNT SETTINGS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Edit admin account
 * Change Password
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Account settings
 *  Account settings
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an Admin Account
 * I have an Admin Account

WHEN

 * I clicked the admin account
 * I clicked the change password

THEN

 * I can change the name of admin
 * I can change the old password 

AND

 * It will save the changes successfully
 * It will save the updated password successfully
 
STATUS

 * Pass
 * Pass
</details>
</details>

<details>
<summary><strong> HR TESTING RESULTS</strong></summary>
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

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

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
 *  Employees
 *  Shifts
 *  Organization 
 *  Reports
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Dashboard
 *  Attendance
 *  Employees
 *  Shifts
 *  Organization 
 *  Reports
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 *  I go to Dashboard
 *  I go to Attendance
 *  I go to Employees
 *  I go to Shifts
 *  I go to Organization 
 *  I go to Reports

THEN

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
 * Pass
</details>

### ATTENDANCE
<details>
<summary><strong>TEST CASES</strong></summary> 

 * View Calendar 
 * Export Log
 * All Branches
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Attendance
 *  Attendance
 *  Attendance
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the calendar 
 * I clicked the export Log button
 * I clicked the filtered branches button

THEN

 * I can change the date to view employees attendance
 * I can export the employees attendance
 * I can view all attendance from other branches
 
AND

 * It will automatically change the date to view employees attendance successfully
 * It will automatically export the employees attendance
 * It will automatically view the  employees attendance successfully

STATUS

 * Pass
 * Pass
 * Pass
</details>

### EMPLOYEES
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Export list
 * Register New Employee
 * Employees profile
 * All departments
 * Branches
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Employees
 *  Employees
 *  Employees
 *  Employees
 *  Employees
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the export list button
 * I clicked the register employee button
 * I clicked the employees profile
 * I clicked the departments filter
 * I clicked the branches filter

THEN

 * I can export the list of employees
 * I can register new employee information
 * It displays the selected employee’s profile information
 * It shows the list of departments
 * it shows the list of branches

AND

 * It will automatically export the employees list successfully
 * It will automatically registered new employee successfully
 * It will successfully shows details such as personal data, attendance, and related records
 * It will successfully  filtered the department
 * It will successfully  filtered the branches

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
 * Pass
</details>

### SHIFTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add new shift
 * Edit shift 
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Shift
 *  Shift
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the new shift button
 * I clicked the edit shift button

THEN

 * I can add new shift
 * I can edit shift

AND

 * It will create new shift successfully
 * It will save the changes successfully

STATUS

 * Pass
 * Pass
</details>

### ORGANIZATION
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Add new department
 * Add new branch
 * Branches
 * Companies
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Organization
 *  Organization
 *  Organization
 *  Organization
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the add button
 * I clicked the add button
 * I clicked the branches filter

THEN

 * I can add new department
 * I can add new branch
 * It show the list of branches 

AND

 * It will add successfully
 * It will add successfully
 * It will successfully  filtered the branches

STATUS

 * Pass
 * Pass
 * Pass
</details>

### REPORTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Attendance reports
 * View history
 * Search bar
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Reports
 *  Reports
 *  Reports
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 * I opened the reports
 * I clicked the view history
 * I clicked the search bar

THEN

 * I set time frame
 * It shows the employee attendance history status
 * I enter employees name 

AND

 * Export the Attendance report
 * It will export successfully
 * It will view the employees name successfully

STATUS

 * Pass
 * Pass
</details>

### ADJUSTMENTS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Search employees
 * Pending
 * Approved
 * Rejected
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 * Adjustments
 * Adjustments
 * Adjustments
 * Adjustments
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account
 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the search bar
 * I clicked the pending filtered
 * I clicked the approved filtered
 * I clicked the rejected filtered

THEN

 * I enter the employees name
 * I can edit adjustments
 * I can change adjustments
 * I can reject the adjustments

AND

 * It will view the employees name successfully
 * It will successfully make an adjustments
 * It will successfully approved the adjustments
 * It will successfully rejected 

STATUS

 * Pass
 * Pass
 * Pass
 * Pass
</details>

### ACCOUNT SETTINGS
<details>
<summary><strong>TEST CASES</strong></summary> 

 * Edit admin account
 * Change Password
</details>

<details>
<summary><strong>PASS</strong></summary>
MODULE

 *  Account settings
 *  Account settings
</details>

<details>
<summary><strong>FAIL</strong></summary>
GIVEN

 * I have an HR Account
 * I have an HR Account

WHEN

 * I clicked the admin account
 * I clicked the change password

THEN

 * I can change the name of admin
 * I can change the old password 

AND

 * It will save the changes successfully
 * It will save the updated password successfully
 
STATUS

 * Pass
 * Pass
</details>
</details>

