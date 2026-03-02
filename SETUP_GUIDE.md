# Student Management System - Setup Guide

## Project Overview
A full-stack Student Management System built with:
- **Frontend**: React.js
- **Backend**: Node.js + Express
- **Database**: MySQL
- **Authentication**: JWT (JSON Web Tokens)
- **Authorization**: Role-based access control (Admin & Student)

---

## 📁 Project Structure

```
Student_Management_System/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js      (Login/Register logic)
│   │   │   └── studentController.js   (CRUD operations)
│   │   ├── routes/
│   │   │   ├── authRoutes.js         (Auth endpoints)
│   │   │   └── studentRoutes.js      (Student endpoints)
│   │   ├── middleware/
│   │   │   └── auth.js               (JWT authentication & authorization)
│   │   ├── config/
│   │   │   └── database.js           (MySQL connection)
│   │   └── server.js                 (Main backend server)
│   ├── package.json
│   ├── .env                          (Environment variables)
│   └── database.sql                  (MySQL schema & sample data)
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   └── Navbar.js             (Navigation bar)
    │   ├── pages/
    │   │   ├── Login.js              (Login page)
    │   │   ├── Register.js           (Registration page)
    │   │   ├── Dashboard.js          (Dashboard with stats)
    │   │   ├── StudentManagement.js  (Admin student management)
    │   │   └── StudentProfile.js     (Student profile)
    │   ├── context/
    │   │   ├── AuthContext.js        (Auth state management)
    │   │   └── PrivateRoute.js       (Protected routes)
    │   ├── styles/
    │   │   ├── Global.css
    │   │   ├── Auth.css
    │   │   ├── Navbar.css
    │   │   ├── Dashboard.css
    │   │   ├── StudentManagement.css
    │   │   └── Profile.css
    │   ├── App.js                    (Main App component with routing)
    │   └── index.js                  (React entry point)
    ├── public/
    │   └── index.html
    └── package.json
```

---

## 🚀 Installation & Setup

### Prerequisites
- **Node.js** and **npm** installed
- **MySQL Server** installed and running
- XAMPP or similar local development environment

---

### Step 1: Database Setup

1. **Open MySQL Command Line or phpMyAdmin**
   
2. **Run the SQL script** (copy and paste content from `backend/database.sql`):
   ```bash
   # Using MySQL CLI
   mysql -u root -p < backend/database.sql
   ```
   
   OR in phpMyAdmin:
   - Go to `http://localhost/phpmyadmin`
   - Click "New" → Create database named `student_management`
   - Copy and paste SQL from `database.sql` into the SQL tab and execute

3. **Verify the database**:
   - Check that `student_management` database is created
   - Tables created: `users` and `students`

---

### Step 2: Backend Setup

1. **Navigate to backend folder**:
   ```bash
   cd Student_Management_System/backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Update .env file** (optional if using default settings):
   ```
   PORT=5000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=          (leave blank if no password)
   DB_NAME=student_management
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   ```

4. **Start the backend server**:
   ```bash
   npm start       # or npm run dev (with nodemon for auto-restart)
   ```
   
   Expected output:
   ```
   Server running on http://localhost:5000
   ```

---

### Step 3: Frontend Setup

1. **Open a NEW terminal window** and navigate to frontend:
   ```bash
   cd Student_Management_System/frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the React development server**:
   ```bash
   npm start
   ```
   
   Expected output:
   - Browser opens automatically to `http://localhost:3000`
   - If not, open browser and go to `http://localhost:3000`

---

## 🔐 Login Credentials

### Admin Account:
- **Email**: `admin@example.com`
- **Password**: `admin123`

### Test Student Account:
- **Email**: `john@example.com`
- **Roll Number**: `CS001`

---

## 📋 Features & How to Use

### 1. **Registration**
- Go to `/register` page
- Fill in details (Name, Email, Password, Role)
- Click "Register"
- New account is created as "Student" or "Admin"

### 2. **Login**
- Enter email and password
- Click "Login"
- Redirected to Dashboard

### 3. **Dashboard**
- View total students count
- View total courses
- See course distribution chart

### 4. **Student Management** (Admin Only)
- **View All Students**: See list of all registered students
- **Add Student**: Click "+ Add Student" button
  - Fill in: Roll Number, Name, Email, Phone, DOB, Gender, Course
- **Edit Student**: Click "Edit" button on any student row
- **Delete Student**: Click "Delete" button (confirmation required)
- **Search**: Search by name, email, or roll number

### 5. **Student Profile**
- View own profile information
- Shows: Name, Email, Role

---

## 🔄 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user (returns JWT token)

### Students (Protected - Admin Only)
- `GET /api/students` - Get all students
- `GET /api/students/:id` - Get student by ID
- `POST /api/students` - Create new student
- `PUT /api/students/:id` - Update student
- `DELETE /api/students/:id` - Delete student
- `GET /api/students/search?query=...` - Search students
- `GET /api/students/stats` - Get dashboard statistics

---

## 🛠️ Troubleshooting

### Backend not starting?
```
Error: connect ECONNREFUSED 127.0.0.1:3306

Solution: Make sure MySQL is running
- Windows: Start MySQL service
- XAMPP: Click "Start" next to MySQL
```

### Port already in use?
```
Error: listen EADDRINUSE: address already in use :::5000

Solution: 
- Change PORT in .env file
- Or kill process using: netstat -ano | findstr :5000
                          taskkill /PID <PID> /F
```

### Can't connect to frontend?
```
Solution: 
- Check if backend is running on port 5000
- Check .env PORT matches backend
- Clear browser cache and refresh
```

### Database connection fails?
```
Solution:
- Verify MySQL username/password in .env
- Check database name is correct
- Ensure database.sql was executed fully
```

---

## 📝 Available Scripts

### Backend:
```bash
npm start          # Start server
npm run dev        # Start with auto-reload (nodemon)
```

### Frontend:
```bash
npm start          # Start development server
npm build          # Build for production
npm test           # Run tests
```

---

## 🔄 Workflow & Project Learning Points

### What You'll Learn:
1. **React Fundamentals**: Components, Context API, Hooks
2. **Routing**: React Router v6 with protected routes
3. **Authentication**: JWT token-based auth
4. **API Integration**: Axios for backend communication
5. **Database**: MySQL with Node.js
6. **REST API Design**: Building CRUD endpoints
7. **Role-Based Access Control**: Admin vs Student permissions
8. **Form Handling**: Validation and submission
9. **Styling**: Modern CSS layouts
10. **State Management**: Context API for global auth state

---

## 🚀 Next Steps / Enhancements

1. **Add validation** on frontend and backend
2. **Add pagination** for student list
3. **Add filters** by course, gender, etc.
4. **Add file upload** for student photo
5. **Add password reset** functionality
6. **Add email notifications**
7. **Implement better error handling**
8. **Add analytics/charts** (Chart.js)
9. **Add student grades/marks** module
10. **Deploy to production** (Heroku, AWS, etc.)

---

## 📧 Support & Notes

- Keep both terminal windows (backend & frontend) open while developing
- Always start backend first, then frontend
- Check browser console for errors (F12)
- Check backend terminal for API errors
- Clear browser localStorage if logged in issues occur: `localStorage.clear()`

---

**Happy Coding! 🎉**
