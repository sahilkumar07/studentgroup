# 🎓 Student Management System

A comprehensive **Student Management System (SMS)** built with **Django** for managing students, staff, courses, subjects, and academic sessions.  
The system also features **real-time notifications** via Firebase, interactive dashboards, and streamlined workflows for attendance, results, feedback, and leave management.

---

## 🚀 Features

### 🧩 Core Functionality
- **Role-based Access**: Separate dashboards and permissions for:
  - **Admin** – Manage staff, students, courses, subjects, and sessions.
  - **Staff** – Take attendance, add results, view notifications, and apply for leave.
  - **Students** – View attendance, results, notifications, and submit feedback or leave applications.

### 🗄️ Backend (Django)
- Developed a robust backend using **Django** framework.
- Designed and optimized **database models** for:
  - Students
  - Staff
  - Courses
  - Subjects
  - Academic Sessions
- Implemented **approval workflows** for leave and feedback modules.

### 🔔 Real-Time Notifications (Firebase)
- Integrated **Firebase Cloud Messaging (FCM)** for:
  - Attendance updates
  - Result announcements
  - Leave approval/rejection
  - Feedback responses

### 📊 Dashboard & Analytics
- Dynamic dashboards for Admin, Staff, and Students:
  - 📚 Subject overview
  - 👩‍🎓 Total students
  - 📊 Attendance charts
  - 📝 Leave status tracking
  - 📈 Attendance vs Leave analysis by subject

### 🧠 Additional Functionalities
- Profile management (edit/view)
- Secure login/logout system
- Data visualization with charts
- Efficient query optimization for large datasets

---

## 🧑‍💻 Role-Based Panels

### 🧑‍🏫 Staff Panel
- View & Edit Profile  
- Add / Edit Results  
- Take & Update Attendance  
- View Notifications  
- Apply for Leave  
- Submit Feedback  

**Example Dashboard Widgets:**
- 👩‍🎓 Total Students  
- 📊 Attendance Taken  
- 📝 Leave Applications  
- 📚 Subjects  
- Charts: *Attendance vs Leave* and *Attendance by Subject*

---

### 👩‍🎓 Student Panel
- View Attendance & Results  
- Receive Notifications  
- Apply for Leave  
- Submit Feedback  

**Example Dashboard Widgets:**
- 📅 Attendance Record  
- 🧾 Results Overview  
- 🔔 Notifications Feed  

---

### 🧑‍💼 Admin Panel
- Manage Students, Staff, Courses, and Subjects  
- Create Sessions  
- Approve Leave and Feedback  
- View System Statistics  

**Example Dashboard Widgets:**
- 👨‍🏫 Total Staff  
- 👩‍🎓 Total Students  
- 🕒 Active Sessions  
- 📊 Performance Summary  

---

## ⚙️ Tech Stack

| Component | Technology Used |
|------------|------------------|
| Backend Framework | Django |
| Database | SQLite / PostgreSQL |
| Authentication | Django Auth |
| Real-Time Notifications | Firebase Cloud Messaging (FCM) |
| Frontend Templates | HTML, CSS, Bootstrap |
| Charts | Chart.js / Django Chart APIs |

---

## 📦 Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/student-management-system.git
   cd student-management-system
