# Complaint Management System (CMS Portal)

A complete end-to-end web application designed to streamline the process of raising, handling, tracking, and analyzing complaints within an organization. This project was developed as a **major project at BEL Hyderabad**, focusing on role-based workflows, automation, and analytics.

---

## 🚀 Project Overview

The **Complaint Portal System** enables users to raise complaints efficiently, allows support teams to manage and resolve issues, and provides administrators with full control and analytics to monitor system performance.

The system is built using the **MERN stack**, with **MySQL** as the primary database, ensuring scalability, reliability, and structured data management.

---

## 🧩 System Workflow

### 👤 User Module
- Users can raise complaints by:
  - Directly entering an issue in an input box  
  - Selecting from predefined options (radio buttons)
- The system cross-checks the complaint with the existing database.
- If a similar solution exists:
  - The user is assisted by an **offline chatbot** (no internet dependency, powered by admin-managed database).
- If no solution is found:
  - The complaint is formally raised for further action.

---

### 🧑‍💻 Sub-User / Support Team Module
- Complaints are categorized into:
  - **Categorized** (already exists in the database)
  - **Uncategorized** (new issues)
- Categorized complaints are resolved directly.
- Uncategorized complaints can be:
  - Accepted by support members
  - Resolved and added to the database for future reference
- Each support member has a **dedicated dashboard** to:
  - Track resolved complaints
  - Monitor individual performance

---

### 🛠️ Admin Module
- Full control over the platform including:
  - User, sub-user, and support team management
  - Database updates
  - Complaint resolution monitoring
  - Feedback analysis
  - Role and permission management
- Integrated **data visualization**:
  - Pie charts
  - Reports for complaint categories, resolution time, and performance
- Ability to:
  - Add new team members
  - Introduce new functionalities
  - Oversee end-to-end complaint handling

---

## ⭐ Key Highlights
- Multi-role authentication (User, Sub-User, Admin)
- Offline chatbot powered by admin-managed database
- Automated complaint categorization
- Dynamic dashboards for support team and admin
- Integrated analytics and performance tracking
- Responsive and scalable user interface

---

## 🛠️ Tech Stack
- **Frontend:** React.js, TypeScript, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Authentication:** Role-based access control
- **Visualization:** Charts & Reports

---

## ▶️ How to Run the Project

### 🖥️ Backend & Frontend Setup

```bash
cd backend
npm install
npm start

cd frontend
npm install
npm run dev
