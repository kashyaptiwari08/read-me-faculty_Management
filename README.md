# Faculty Leave & Student Query Portal

A web-based Faculty Leave & Student Query Portal designed to simplify faculty leave management, lecture substitution, and student academic query handling through a centralized platform.

The system provides separate dashboards and role-based access for Students, Faculty Members, and HOD/Administrators, helping improve communication, transparency, and administrative efficiency within an educational institution.

## Features

### 1.  User Authentication & Access Control 
- Secure user login.
- Role-based access for Students, Faculty, and HOD/Admin.
- Change password functionality.
- HOD/Admin can create users and reset passwords.
- Search users by name or email.
- Filter users based on their roles.

### 2. Faculty Leave Management
- Faculty members can submit leave requests with dates and reasons.
- HOD/Admin can approve or reject leave applications.
- Faculty can view leave request status and history.
- Faculty can cancel pending leave requests.
- HOD/Admin can search leave requests by faculty, reason, and dates.

### 3. Lecture Substitution Management
- Identify lectures affected by approved faculty leave.
- HOD/Admin can assign substitute faculty members.
- Assigned faculty can view their substitution duties.

### 4. Student Query Management
- Students can submit academic queries.
- Queries can be categorized and tracked.
- Faculty/HOD can view and respond to queries.
- Students can view query responses and status updates.

### 5. Notifications
- Notifications for important leave-related updates.
- Updates regarding lecture substitution assignments.
- Notifications when students receive responses to their queries.

### 6. HOD/Admin Dashboard & Reports
- Needs Attention section.
- Overview of administrative activities.
- Faculty workload reports.
- Search and filter leave records.
- Download reports in CSV format.

## Technology Stack

**Backend**
- Python
- FastAPI
- Uvicorn
- Pytest

**Frontend**
- Web-based user interface.

**API Documentation**
- Swagger UI (FastAPI)

## Project Setup & Installation

Follow the steps below to set up and run the backend locally.

### Prerequisites

Make sure you have installed:

- Python
- Git
- A code editor such as Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/Kanishka-tyagi/Faculty-management-portal
```

Navigate to the project directory:

```bash
cd Faculty-management-portal
```

### 2. Navigate to the Server Directory

```bash
cd server
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows (Command Prompt / PowerShell):**

```bash
venv\Scripts\activate
```

**Git Bash:**

```bash
source venv/Scripts/activate
```

### 5. Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

### 6. Initialize / Seed the Database

Run the following command to initialize the application with seed data:

```bash
python -m app.seed
```

### 7. Start the FastAPI Server

```bash
uvicorn app.main:app --reload
```

The backend server will start locally at:

```text
http://localhost:8000
```

### 8. Access API Documentation

FastAPI provides interactive API documentation through Swagger UI.

Open the following URL in your browser:

```text
http://localhost:8000/docs
```

## Demo Login Credentials

The following accounts are available for testing the application.

**Default password for all demo accounts:** `Password@123`

| Email | Role |
|---|---|
| hod@college.edu | HOD / Admin |
| a@college.edu | Faculty |
| b@college.edu | Faculty |
| c@college.edu | Faculty |
| s1@college.edu | Student |
| s2@college.edu | Student |

**Note:** These are demo credentials. Change default passwords before using the application in a real environment.

## Password Requirements

New passwords must satisfy the following conditions:

- Minimum 8 characters.
- Must contain at least one letter.
- Must contain at least one number.

Users can change their passwords using the **Change Password** option available in the application header.

## Running Tests

To execute the backend test suite, run:

```bash
pytest
```

This runs the available automated tests for the application.

## Project Objectives

The main objectives of this project are:

- Digitize the faculty leave application and approval process.
- Reduce manual paperwork and administrative workload.
- Simplify lecture substitution management.
- Provide students with a structured platform for academic queries.
- Improve communication between students, faculty, and administrators.
- Maintain transparent records and provide administrative reports.

## User Roles

| User Role | Responsibilities |
|---|---|
| Student | Submit academic queries, track query status, and view faculty responses. |
| Faculty | Apply for leave, view leave status, manage pending requests, view substitution duties, and respond to assigned queries. |
| HOD / Admin | Manage users, approve/reject leave, assign substitute faculty, monitor queries, and generate reports. |

## Future Scope

- Integration with institutional email or SMS notifications.
- Enhanced reporting and analytics.
- Integration with existing college management systems.
- Additional administrative automation.

## License

This project is developed for academic and educational purposes.
