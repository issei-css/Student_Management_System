# 🎓 Student Management System

A professional full-stack web application for managing students with authentication, role-based access control, and CRUD operations.

## ✨ Features

✅ **User Authentication** - Secure login/register with JWT tokens  
✅ **Role-Based Access** - Admin & Student roles with different permissions  
✅ **Admin Dashboard** - Statistics and course distribution overview  
✅ **Student Management** - Create, Read, Update, Delete students  
✅ **Search & Filter** - Find students by name, email, or roll number  
✅ **Responsive Design** - Works on desktop and mobile devices  
✅ **Secure API** - Token-based authentication and authorization  

---

## 🛠️ Tech Stack

### Frontend
- React 18
- React Router v6
- Axios (API calls)
- CSS3 (Modern styling)

### Backend
- Node.js
- Express.js
- MySQL
- JWT (Authentication)
- bcryptjs (Password hashing)

---

## 📦 Quick Start

### Prerequisites
- Node.js & npm installed
- MySQL running
- 2 terminal windows

### Setup (5 minutes)

**1. Database Setup**
```bash
# Run SQL from backend/database.sql in MySQL
```

**2. Backend**
```bash
cd backend
npm install
npm start
# Server runs on http://localhost:5000
```

**3. Frontend** (NEW TERMINAL)
```bash
cd frontend
npm install
npm start
# Opens http://localhost:3000
```

---

## 🔐 Demo Credentials

**Admin Account:**
- Email: `admin@example.com`
- Password: `admin123`

**Student Account:**
- Email: `john@example.com`
- Password: `12345` (register as student)

---

## 📄 Directory Structure

```
backend/
├── src/
│   ├── controllers/     (Business logic)
│   ├── routes/         (API endpoints)
│   ├── middleware/      (JWT auth)
│   └── config/         (Database)
├── database.sql        (Schema setup)
└── package.json

frontend/
├── src/
│   ├── pages/          (Components)
│   ├── context/        (Auth state)
│   ├── styles/         (CSS)
│   ├── App.js          (Main app)
│   └── index.js        (Entry point)
└── package.json
```

---

## 📚 Learn These Concepts

1. **React Hooks** - useState, useContext, useEffect
2. **React Router** - Protected routes, navigation
3. **JWT Authentication** - Token-based security
4. **REST APIs** - CRUD operations
5. **MySQL** - Database design & queries
6. **State Management** - Context API
7. **Form Handling** - Input validation
8. **API Integration** - Axios & async/await
9. **CSS Styling** - Modern layouts & responsive design
10. **Role-Based Access Control** - Permissions management

---

## 📖 Full Documentation

See [SETUP_GUIDE.md](SETUP_GUIDE.md) for:
- Detailed setup instructions
- Complete API documentation
- Features explanation
- Troubleshooting guide
- Enhancement ideas

---

## 🎯 What You Can Do

### As Admin
- View dashboard with statistics
- Add new students
- Edit student information
- Delete students
- Search and filter students
- View course distribution

### As Student
- View own profile
- View dashboard
- See course information

---

## 🚀 Next Steps

1. ✅ Follow the [SETUP_GUIDE.md](SETUP_GUIDE.md)
2. ✅ Run the project locally
3. ✅ Test all features with demo credentials
4. ✅ Explore the code and understand the flow
5. ✅ Add your own enhancements

---

## 💡 Key Learning Outcomes

By building this project, you will understand:
- How to build a complete full-stack application
- Authentication and authorization systems
- Database design and SQL queries
- RESTful API design patterns
- Modern React development practices
- State management with Context API
- Protected routing in React
- Form validation and error handling
- Professional code organization

---

## 📝 Notes

- **Backend** must run first (port 5000)
- **Frontend** runs on port 3000
- Both terminals must stay open during development
- Clear `localStorage` if you face login issues
- Check browser console (F12) for any errors

---

## 🎓 Portfolio Project

This project is perfect for your portfolio because it demonstrates:
- Full-stack development skills
- Authentication & security knowledge
- Database design experience
- REST API development
- React.js expertise
- Professional code structure
- Real-world problem solving

---

**Ready to start? Follow [SETUP_GUIDE.md](SETUP_GUIDE.md)! 🚀**
