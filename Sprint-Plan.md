# 8-Week Execution Plan (Agile Sprints)

This page outlines the 8-week Agile sprint plan for the Biometric Integrated Timekeeping System.

---

<details>
<summary><strong>Sprint 1: Foundation & Connectivity (Weeks 1-2)</strong></summary>

**Goal:** A running server that can talk to the database and a basic "Hello World" from the Biometric Device.

**Backend Team:**
- Initialize Express.js project with TypeScript (recommended for stability).
- Setup PostgreSQL and connect Prisma ORM.
- **Critical Task:** Test the ZKTeco SDK connection. Create a simple script to ping the device and receive a signal.

**Frontend Team:**
- Initialize Next.js project.
- Build the Login Page UI and the Main Layout (Sidebar/Navbar).

**Auth Team:**
- Design the Database Schema (User, Role, Attendance tables).
- Implement JWT generation on login.

</details>

<details>
<summary><strong>Sprint 2: The Core Logic (Weeks 3-4)</strong></summary>

**Goal:** An employee can scan a finger, and it saves to the database.

**Backend:**
- Implement the "Real-time Monitor" or "Polling" logic using the ZKTeco SDK to listen for attendance events.
- Create API endpoints: `POST /login`, `GET /attendance/my-history`.

**Frontend:**
- Connect the Login page to the Backend API.
- Build the "My Attendance" dashboard for employees.

**DevOps:**
- Dockerize the Postgres database so everyone has the same local data.

</details>

<details>
<summary><strong>Sprint 3: Administration & Reporting (Weeks 5-6)</strong></summary>

**Goal:** Admins can manage users and see reports.

**Backend:**
- Create "CRUD" endpoints for Employees.
- Implement "Role-Based Access Control" (Middleware to check if user is Admin).
- Create an endpoint to export data (CSV/PDF) for the HR report requirements.

**Frontend:**
- Build the Admin Dashboard (User Management table, Daily Attendance view).
- Implement the Report Generation button.

</details>

<details>
<summary><strong>Sprint 4: Polish, Testing & Deployment (Weeks 7-8)</strong></summary>

**Goal:** Bug fixing and final setup.

**QA Team:**
- Run "Black-box testing" to try and break the system (e.g., duplicate scans, unplugging the device).

**DevOps:**
- Finalize `docker-compose.yml` to run Frontend, Backend, and DB together.
- Deploy to the "Staging" environment for a final demo.

</details>
