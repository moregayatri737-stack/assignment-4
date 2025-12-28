Job Application Tracker (Frontend)
A simple web application to manage and track job applications.
Users can log in, add job applications, view them in a table, search, filter, sort and see a dashboard summary.

This project is part of the Full Stack Development – Week 6 Assignment (Frontend only).

📌 Features
Fake Login (Context API based)
hrmanager@gmail.com → role: manager
Any other email → role: user
Protected routes using React Router
/dashboard
/add-application
/applications
Add Job Application
Company name, job title, type, status, location, date, notes
Form validation + error messages
Applications Table
Search by company name
Filter by job type and status
Sort by company (A–Z)
Sort by applied date (New → Old)
Pagination (5 records per page)
Delete application (optional feature)
Dashboard Summary
Total applications
Count by status: Applied, Interview Scheduled, Selected, Rejected
Last 5 applications list
Basic responsive UI with custom CSS
🛠 Tech Stack
React (Create React App)
React Router DOM
Context API (for auth and applications state)
JavaScript (ES6)
CSS (custom styles.css)
📂 Project Structure (Important Folders/Files)
src/
 ├─ components/
 │   ├─ Navbar.jsx
 │   └─ PrivateRoute.jsx
 ├─ context/
 │   └─ AuthContext.jsx
 ├─ pages/
 │   ├─ Home.jsx
 │   ├─ Login.jsx
 │   ├─ Dashboard.jsx
 │   ├─ AddApplication.jsx
 │   └─ Applications.jsx
 ├─ App.jsx
 ├─ index.js
 └─ styles.css
🚀 How to Run the Project
Clone or download the project folder.

Open terminal in the project directory:

bash
Copy code
cd job-tracker-app
Install dependencies:

bash
Copy code
npm install
Start the development server:

bash
Copy code
npm start
Open in browser:

text
Copy code
http://localhost:3000
