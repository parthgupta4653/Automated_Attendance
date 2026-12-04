# Automated Attendance System

A web-based student attendance portal developed using Node.js, Express and MySQL as part of a college course project.

The application provides a student dashboard for accessing enrolled courses, viewing profile information and exporting sample attendance reports.

## Features

- Session-based user authentication using Passport.js.
- Password verification using bcrypt.
- Personalized student dashboard based on enrolled courses.
- Student profiles displaying academic and personal information retrieved from MySQL.
- Server-side rendering using EJS templates.
- CSV export for attendance reports using sample records.
- Prototype interfaces for teacher dashboards and profiles.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript, EJS
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Authentication:** Passport.js, bcrypt, Express Session

## Project Structure

```text
Automated_Attendance/
├── public/
│   ├── icons/
│   ├── profilepics/
│   ├── CSS files
│   └── JavaScript files
├── views/
│   ├── login.ejs
│   ├── home_page.ejs
│   ├── home_teacher.ejs
│   ├── profile.ejs
│   ├── profile_teacher.ejs
│   └── post.ejs
├── server.js
├── package.json
└── package-lock.json
```

## Running Locally

Clone the repository and install the dependencies:

```bash
git clone https://github.com/parthgupta4653/Automated_Attendance.git
cd Automated_Attendance
npm install
```

Set up a local MySQL database named `cs102` with a `users` table containing the following fields:

- id
- name
- email
- hashedpassword
- type
- subjects
- batch
- branch

Configure the database connection in `server.js` and populate the table with sample user records containing bcrypt-hashed passwords.

Start the application:

```bash
npm start
```

The application runs at `http://localhost:3000`.

## Project Status

This project is an academic prototype. Student authentication, course-based dashboards and profile retrieval are implemented. Teacher-side interfaces and attendance report generation are preliminary implementations rather than a complete attendance management system.
