# 🤝 Volunteer Management System

### Volunteer Program & Participation Management

A full-stack web application built using **Python, Flask, and MySQL** to manage volunteer registrations, organize community programs, track attendance, and monitor volunteer participation.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 👤 Volunteer Registration | Volunteers can register and await admin approval |
| 🔐 Role-Based Login | Separate login for Admin and Volunteer |
| ✅ Admin Approval | Admin can approve or reject volunteer registrations |
| 📋 Program Management | Admin can create and manage volunteer programs |
| 📝 Program Enrollment | Volunteers can browse and enroll in programs |
| ✔️ Attendance Tracking | Admin marks attendance and logs hours per session |
| 📊 Dashboard Analytics | Displays statistics for admins and volunteers |
| 📜 Activity History | Volunteers can view their participation history |
| 🏆 Certificates | Volunteers can view and print participation certificates |
| 💬 Feedback Collection | Volunteers can submit ratings and feedback |
| 📈 Reports | Admin can generate and print participation reports |
| 📅 Program Calendar | Calendar view of scheduled programs |

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| Fonts | Syne, Instrument Sans (Google Fonts) |

## 📁 Project Structure

```text
volunteer_system/
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── admin_dashboard.html
│   ├── volunteer_dashboard.html
│   ├── manage_volunteers.html
│   ├── programs.html
│   ├── attendance.html
│   ├── activity_history.html
│   ├── reports.html
│   ├── certificates.html
│   ├── feedback.html
│   └── create_program.html
├── app.py
├── database.sql
├── requirements.txt
└── README.md
```

## 🚀 Installation and Setup

### Prerequisites

- Python
- MySQL Server
- Git
- Web browser

### 1. Clone the Repository

```bash
git clone https://github.com/VaishnaviSuresh57/volunteer_system.git
cd volunteer_system
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Create the MySQL Database

Open MySQL and execute:

```sql
CREATE DATABASE volunteer_system;
USE volunteer_system;
```

Then execute the queries available in `database.sql` to create the required tables.

### 4. Configure Database Connection

Update the MySQL connection settings in `app.py`:

```python
db = mysql.connector.connect(
    host="localhost",
    user="root",
    password="your_password",
    database="volunteer_system"
)
```

Replace `your_password` with your local MySQL password. Avoid committing real database credentials to GitHub.

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Browser

```text
http://localhost:5000
```

## 🗄️ Database Tables

| Table | Purpose |
|---|---|
| `admins` | Admin login credentials |
| `volunteers` | Volunteer registrations |
| `programs` | Volunteer programs |
| `enrollments` | Program enrollments |
| `attendance` | Session attendance records |
| `feedback` | Volunteer feedback and ratings |

## 🖥️ Application Screenshots

### 🔐 Login Page
![Login Page](images/Screenshot_login.png)

### 📝 Registration Page
![Registration Page](images/Screenshot_register.png)

### 🧑‍💼 Admin Dashboard
![Admin Dashboard](images/Screenshot_admindashboard.png)

### 🙋 Volunteer Dashboard
![Volunteer Dashboard](images/Screenshot_volunteer_dashboard.png)

### 📋 Programs
![Programs](images/Screenshot_programs.png)

### ➕ Create Program
![Create Program](images/Screenshot_create_programs.png)

### 📅 Attendance Tracking
![Attendance Tracking](images/Screenshot_attendance_Tracking.png)

### 📊 Reports
![Reports](images/Screenshot_reports.png)

### 🖨️ Report Print
![Report Print](images/Screenshot_report_print.png)

### 🏅 Certificate
![Certificate](images/Screenshot_certificate.png)

### 💬 Feedback
![Feedback](images/Screenshot_feedback.png)

## 🔒 Security Note

- Do not expose database passwords or other sensitive credentials in public repositories.
- Change the default admin password before deployment.
- Avoid storing real volunteer personal information in publicly accessible files.

## 👩‍💻 Developed By

**Vaishnavi S**

Volunteer Management System — 2026

---

<p align="center">
  <b>Connecting Volunteers. Organizing Programs. Making an Impact. 🤝</b>
</p>
