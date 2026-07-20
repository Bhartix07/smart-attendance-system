# Smart Attendance Management System
live demo:https://attendance-management-system-zzpz.vercel.app/login

A comprehensive web application for managing student attendance across courses and sections with role-based access control for administrators, faculty, and students.

![GitHub](https://img.shields.io/badge/github-Bhartix07-blue?logo=github)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-Active-brightgreen)

## 🎯 Overview

The Smart Attendance Management System is a full-stack web application designed to streamline attendance tracking in educational institutions. It provides:

- **Real-time attendance marking** for faculty
- **Attendance tracking and analytics** for students  
- **Medical certificate management** for eligible absences
- **Administrative controls** for course and student management
- **Role-based dashboards** with actionable insights

---

## ✨ Features

### 👨‍🏫 Faculty Features
- Mark attendance for lectures by section
- Manage courses and course sections
- View and approve medical certificates
- Track attendance statistics per batch

### 👨‍🎓 Student Features
- View personal attendance records
- Upload medical certificates for absences
- Track attendance percentage per course
- Download attendance reports

### 👨‍💼 Admin Features
- Manage faculty accounts
- Manage student enrollment
- Configure courses and batches
- System-wide attendance monitoring

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls
- **ESLint** - Code quality

### Backend
- **Node.js/Express** or **Python/Django** (to be configured)
- **MySQL** - Relational database

### Database
- **MySQL 8.0+**
- Normalized schema with stored procedures
- Entity Relationship Diagram included

### DevOps & Tools
- **Git** - Version control
- **GitHub** - Repository hosting
- **Docker** (optional) - Containerization

---

## 📁 Project Structure

```
.
├── Frontend/                    # React + Vite frontend application
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Page components (Admin, Faculty, Student)
│   │   ├── services/           # API service calls
│   │   ├── contexts/           # React context (Auth, Theme)
│   │   ├── utils/              # Helper functions
│   │   └── styles/             # Global styles
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── Database/                    # Database schema & procedures
│   ├── procedures.sql          # SQL stored procedures
│   └── Normalization/          # Database normalization docs
│
├── ERD/                         # Entity Relationship Diagrams
│   ├── ATTENDANCE MANAGEMENT ERD.drawio.xml
│   ├── ATTENDANCE MANAGEMENT ERD.drawio.png
│   └── tables.sql              # Table definitions
│
├── docs/                        # Documentation
│   ├── information_gathering.md
│   └── Procedures_implementation/
│
└── README.md                    # This file
```

---

## 🚀 Quick Start

### Prerequisites
- **Node.js 16+** and npm/yarn
- **MySQL 8.0+** running locally or remotely
- **Git**

### Frontend Setup

```bash
# Navigate to frontend directory
cd Frontend

# Install dependencies
npm install

# Create .env file with backend API URL
echo "VITE_API_URL=http://localhost:5000/api" > .env.local

# Start development server
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Database Setup

```bash
# Import the database schema
mysql -u root -p < ERD/tables.sql

# Import stored procedures
mysql -u root -p attendance_system < Database/procedures.sql
```

### Backend Setup (To be implemented)
```bash
# Configuration will be added when backend framework is chosen
```

---

## 🔐 Authentication & Authorization

The system uses role-based access control:

| Role | Access Level | Key Pages |
|------|-------------|-----------|
| **Admin** | Full system control | Manage Faculty, Students, Courses |
| **Faculty** | Attendance marking | Mark Attendance, Approve Certificates |
| **Student** | Personal records | View Attendance, Upload Certificates |
| **Guest** | Login only | Login Page |

---

## 📊 Database Schema Highlights

### Key Tables
- `users` - User accounts (admin, faculty, students)
- `courses` - Course information
- `sections` - Course sections/batches
- `attendance` - Attendance records
- `medical_certificates` - Medical certificate uploads
- `lectures` - Lecture scheduling

For detailed schema, see [ERD](./ERD/ATTENDANCE%20MANAGEMENT%20ERD.drawio.xml)

---

## 📝 API Endpoints (To be documented)

Once backend is implemented, API documentation will be added including:
- Authentication endpoints
- Attendance endpoints
- Course management endpoints
- Certificate management endpoints
- Student/Faculty/Admin endpoints

---

## 🧪 Testing

```bash
# Frontend tests
cd Frontend
npm run test          # Run unit tests (when configured)
npm run lint          # Run ESLint
npm run preview       # Build preview
```

---

## 🐛 Known Issues & TODO

- [ ] Backend API implementation
- [ ] Automated testing suite
- [ ] Email notifications for certificates
- [ ] SMS alerts for low attendance
- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Dark mode refinement

---

## 📄 Documentation

- [Frontend Setup Guide](./Frontend/SETUP_GUIDE.md)
- [UI Component Architecture](./docs/Procedures_implementation/UI_COMPONENT_ARCHITECTURE.md)
- [Implementation Roadmap](./docs/Procedures_implementation/IMPLEMENTATION_ROADMAP.md)
- [UI Wireframes & Mockups](./docs/Procedures_implementation/UI_WIREFRAMES_MOCKUPS.md)

---

## 👥 Team & Contributors

```
Name                      Roll No.       GitHub
─────────────────────────────────────────────────────
Punitha Narasegowda       23BCS081       
Pushpraj Bharti           23BCS082       @Bhartix07
Rajat Sharma              23BCS083       
Rajeev Ranjan             23BCS084       
```

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📞 Support & Contact

For issues, questions, or suggestions:
- Open an [Issue](https://github.com/Bhartix07/smart-attendance-system/issues)
- Check [Discussions](https://github.com/Bhartix07/smart-attendance-system/discussions)

---

## 🔄 Version History

**v1.0.0** (2026-07-20)
- Initial project setup with React frontend
- Database schema and ERD completed
- UI/UX designs finalized
- Ready for backend implementation

---

**Last Updated:** July 20, 2026
