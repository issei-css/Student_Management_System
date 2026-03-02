# Architecture Overview

## System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT BROWSER                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │            REACT FRONTEND (Port 3000)                │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │ Authentication Pages                         │   │   │
│  │  │ - Login                                       │   │   │
│  │  │ - Register                                    │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │ Protected Pages                              │   │   │
│  │  │ - Dashboard (Stats)                          │   │   │
│  │  │ - Student Management (Admin Only)            │   │   │
│  │  │ - Student Profile                            │   │   │
│  │  │ - Navbar & Navigation                        │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │ State Management                             │   │   │
│  │  │ - AuthContext (Global user & auth state)    │   │   │
│  │  │ - PrivateRoute (Protected routing)           │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕ (Axios API Calls)
                    JWT Authorization Header
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                  EXPRESS BACKEND (Port 5000)                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Route Handlers & Controllers               │   │
│  │                                                       │   │
│  │  /api/auth/                                          │   │
│  │  ├── POST /register → authController.register()      │   │
│  │  └── POST /login → authController.login()            │   │
│  │                                                       │   │
│  │  /api/students/                                      │   │
│  │  ├── GET / → studentController.getAllStudents()      │   │
│  │  ├── GET /:id → studentController.getStudentById()   │   │
│  │  ├── POST / → studentController.createStudent()      │   │
│  │  ├── PUT /:id → studentController.updateStudent()    │   │
│  │  ├── DELETE /:id → studentController.deleteStudent() │   │
│  │  ├── GET /search → studentController.searchStudents()│   │
│  │  └── GET /stats → studentController.getDashStats()   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Middleware (Authentication)             │   │
│  │ ├── authenticateToken() - Verify JWT               │   │
│  │ └── authorizeRole() - Check user role              │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Database Connection Layer                    │   │
│  │ - MySQL connection pool                             │   │
│  │ - Async/Await queries                              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕ (Query/Response)
┌─────────────────────────────────────────────────────────────┐
│                      MySQL DATABASE                         │
│  ┌──────────────────────┐      ┌──────────────────────┐    │
│  │  users Table         │      │  students Table      │    │
│  ├──────────────────────┤      ├──────────────────────┤    │
│  │ id (PK)              │      │ id (PK)              │    │
│  │ name                 │      │ roll_number (UQ)     │    │
│  │ email (UQ)           │      │ name                 │    │
│  │ password (hashed)    │      │ email (UQ)           │    │
│  │ role (enum)          │      │ phone                │    │
│  │ created_at           │      │ date_of_birth        │    │
│  │ updated_at           │      │ gender               │    │
│  │                      │      │ course               │    │
│  │ Rows:                │      │ enrollment_date      │    │
│  │ - Admin              │      │ created_at           │    │
│  │ - Students           │      │ updated_at           │    │
│  │                      │      │                      │    │
│  │                      │      │ Rows:                │    │
│  │                      │      │ - Sample students    │    │
│  │                      │      │ - User can add more  │    │
│  └──────────────────────┘      └──────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## Authentication Flow

```
┌──────────────────────────────────────────────┐
│  User visits Login Page                      │
├──────────────────────────────────────────────┤
│  1. User enters Email & Password             │
│  2. Forms submitted to /api/auth/login       │
│  3. Backend verifies credentials             │
│  4. Password compared with bcrypt hash       │
│  5. JWT token generated (24h expiry)         │
│  6. Token sent to frontend                   │
│  7. Token stored in localStorage            │
│  8. User object stored in localStorage      │
│  9. AuthContext updated                      │
│  10. User redirected to Dashboard           │
└──────────────────────────────────────────────┘

          All subsequent API requests:
          Header: Authorization: Bearer {token}
          
┌──────────────────────────────────────────────┐
│  Backend Middleware Verifies Token           │
├──────────────────────────────────────────────┤
│  1. Extracts token from Authorization header │
│  2. Validates signature with JWT_SECRET      │
│  3. Checks token expiry                      │
│  4. Sets req.user with decoded data         │
│  5. Checks user role for authorization      │
│  6. Executes route handler or denies access │
└──────────────────────────────────────────────┘
```

---

## Data Flow Diagram

### Creating a New Student (Admin Only)

```
Admin Form Input
    ↓
handleSubmit() in StudentManagement.js
    ↓
axios.post('/api/students', formData)
    ↓
Backend Route: POST /api/students
    ↓
Middleware: authenticateToken (verify JWT)
    ↓
Middleware: authorizeRole('admin') (check role)
    ↓
Controller: createStudent()
    ↓
Database Query: INSERT INTO students
    ↓
MySQL: Insert row in students table
    ↓
Response: { message: 'Student created', studentId: X }
    ↓
Frontend: setState & refresh student list
    ↓
UI: Updated table with new student
```

---

## Role-Based Access Control

```
┌─────────────────────────────────────────────┐
│                   ADMIN                     │
├─────────────────────────────────────────────┤
│ ✓ View Dashboard                            │
│ ✓ View all students                         │
│ ✓ Add students                              │
│ ✓ Edit students                             │
│ ✓ Delete students                           │
│ ✓ Search students                           │
│ ✓ View statistics                           │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│                  STUDENT                    │
├─────────────────────────────────────────────┤
│ ✓ View own profile                          │
│ ✓ View dashboard                            │
│ ✗ Cannot access student management          │
│ ✗ Cannot add/edit/delete students           │
└─────────────────────────────────────────────┘
```

---

## Component Tree

```
App.js
├── AuthProvider (Context)
│   ├── Router (React Router v6)
│   │   ├── Login (Public)
│   │   ├── Register (Public)
│   │   ├── PrivateRoute
│   │   │   ├── Dashboard
│   │   │   │   └── (Navbar)
│   │   │   ├── StudentProfile
│   │   │   │   └── (Navbar)
│   │   │   └── StudentManagement (Admin Only)
│   │   │       ├── (Navbar)
│   │   │       ├── Search Form
│   │   │       ├── Student Form Modal
│   │   │       └── Students Table
│   │   └── 404 Redirect
│   │
│   └── Global AuthContext
│       ├── User state
│       ├── Token state
│       ├── Login function
│       ├── Register function
│       └── Logout function
```

---

## Request Response Cycle

```
CLIENT (React)                    SERVER (Express)             DATABASE (MySQL)
    │                                  │                            │
    │──→ POST /api/auth/login ────→   │                            │
    │    (email, password)             │                            │
    │                                  │                            │
    │                                  │──→ Query user table ───→   │
    │                                  │                            │
    │                                  │←── Return user row ────←   │
    │                                  │                            │
    │                                  │ (bcrypt.compare password)  │
    │                                  │ (jwt.sign token)           │
    │                                  │                            │
    │←─ { token, user } ──────────────│                            │
    │                                  │                            │
    │ (save token to localStorage)     │                            │
    │                                  │                            │
    │──→ GET /api/students ────────→  │                            │
    │    Authorization: Bearer {token} │                            │
    │                                  │ (verify token)             │
    │                                  │ (authorize role: admin)    │
    │                                  │                            │
    │                                  │──→ Query students ────→   │
    │                                  │                            │
    │                                  │←── Return rows ───────←   │
    │                                  │                            │
    │←─ [students array] ─────────────│                            │
    │                                  │                            │
    │ (render in table)                │                            │
```

---

## Environment & Dependencies

### Backend Dependencies
- **express**: Web framework for Node.js
- **mysql2**: MySQL database driver with Promise support
- **cors**: Enable Cross-Origin Resource Sharing
- **jsonwebtoken**: Create and verify JWT tokens
- **bcryptjs**: Hash passwords securely
- **dotenv**: Load environment variables from .env
- **body-parser**: Parse incoming request bodies

### Frontend Dependencies
- **react**: UI library
- **react-router-dom**: Client-side routing
- **axios**: HTTP client for API calls
- **react-scripts**: Build configuration for Create React App

---

## Security Measures Implemented

1. **Password Hashing**: bcryptjs (10 salt rounds)
2. **JWT Tokens**: 24-hour expiry
3. **Authorization Middleware**: Role-based access control
4. **SQL Queries**: Prepared statements (MySQL2)
5. **CORS**: Configured for localhost only
6. **Environment Variables**: Sensitive data in .env

---

This architecture ensures:
✅ Separation of concerns  
✅ Secure authentication and authorization  
✅ Scalable database design  
✅ RESTful API standards  
✅ Reusable components  
✅ Professional code organization  
