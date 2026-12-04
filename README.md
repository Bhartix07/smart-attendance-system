# Attendance Management System

A role-based web application for managing student attendance. Faculty mark lecture-wise attendance, students track their own percentage, and the system automatically flags defaulters and handles medical certificate requests.

**Live demo:** https://attendance-management-system-zzpz.vercel.app/login

## Demo Login

Use these accounts to explore each role:

| Role    | Username / Email      | Password      |
|---------|-----------------------|---------------|
| Admin   | `[ADD DEMO USERNAME]` | `[ADD PASSWORD]` |
| Faculty | `[ADD DEMO USERNAME]` | `[ADD PASSWORD]` |
| Student | `[ADD DEMO USERNAME]` | `[ADD PASSWORD]` |

> These are demo accounts only. Do not use real credentials.

## Features

- **Role-based login** for students and faculty, each with their own dashboard and permissions
- **Lecture-wise attendance tracking** so attendance is recorded per lecture, not just per day
- **Automatic attendance percentage calculation** for every student and subject
- **Defaulter identification** that flags students below the required attendance threshold
- **Medical certificate requests** that students can submit and faculty can review
- **Relational database design** with structured tables and relationships between students, faculty, subjects and lectures

## Tech Stack

| Layer      | Technology                    |
|------------|-------------------------------|
| Database   | SQL (relational schema)       |
| Frontend   | `[ADD, e.g. React / HTML-CSS-JS]` |
| Backend    | `[ADD, e.g. Node.js / Express]`   |
| Deployment | Vercel                        |

## Database Design

The schema is built around these main entities (update to match your actual tables):

- `[students]`
- `[faculty]`
- `[subjects]`
- `[lectures]`
- `[attendance]`
- `[medical_requests]`

`[ADD an ER diagram image here: docs/er-diagram.png]`

## Screenshots

`[ADD 2-3 screenshots: login page, faculty attendance page, student dashboard]`

## Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Bhartix07/smart-attendance-system.git
cd smart-attendance-system

# 2. Install dependencies
[ADD, e.g. npm install]

# 3. Set up the database
[ADD, e.g. run schema.sql]

# 4. Add environment variables (see .env.example)
[ADD, e.g. DATABASE_URL=...]

# 5. Start the app
[ADD, e.g. npm run dev]
```

## What I Learned

- Designing a normalized relational schema and writing SQL for attendance calculations
- Implementing role-based access control
- Working on a collaborative project using Git and GitHub
- Deploying a web application on Vercel

## Author

**Bharti Kumari**
[GitHub](https://github.com/Bhartix07) | [LinkedIn](https://www.linkedin.com/in/bharti-kumari-35ab542ba/)
