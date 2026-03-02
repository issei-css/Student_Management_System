# 📁 Complete File Structure & Descriptions

## Root Level Files

```
Student_Management_System/
├── README.md                 ← START HERE - Project overview
├── QUICK_START.md           ← Quick commands to run everything
├── SETUP_GUIDE.md           ← Detailed setup instructions
├── ARCHITECTURE.md          ← System design & data flow
├── FILE_STRUCTURE.md        ← This file
├── .gitignore              ← Git ignore file
├── backend/                 ← Backend Node.js/Express project
└── frontend/                ← Frontend React project
```

---

## Backend Structure

### Root Backend Files

```
backend/
├── package.json             ← Dependencies & scripts
├── .env                     ← Environment variables (DB credentials, JWT secret)
├── database.sql             ← MySQL script to create tables & sample data
└── src/
    ├── server.js            ← Main Express app (entry point)
    ├── config/
    │   └── database.js      ← MySQL connection pool
    ├── middleware/
    │   └── auth.js          ← JWT authentication & authorization
    ├── controllers/
    │   ├── authController.js    ← Login/Register logic
    │   └── studentController.js ← Student CRUD operations
    └── routes/
        ├── authRoutes.js        ← Auth endpoints
        └── studentRoutes.js     ← Student endpoints
```

### Backend File Descriptions

| File | Purpose |
|------|---------|
| `package.json` | Project metadata & npm dependencies |
| `.env` | Database credentials & JWT secret |
| `database.sql` | MySQL schema setup |
| `server.js` | Express app initialization & routing |
| `config/database.js` | MySQL connection pool setup |
| `middleware/auth.js` | JWT token verification & role checking |
| `controllers/authController.js` | Authentication logic (register, login) |
| `controllers/studentController.js` | Student CRUD operations |
| `routes/authRoutes.js` | Auth API routes (/api/auth/*) |
| `routes/studentRoutes.js` | Student API routes (/api/students/*) |

---

## Frontend Structure

### Root Frontend Files

```
frontend/
├── package.json             ← React dependencies & scripts
├── public/
│   └── index.html          ← HTML entry point
└── src/
    ├── index.js             ← React app entry point
    ├── App.js              ← Main component & routing
    ├── pages/
    │   ├── Login.js         ← Login page component
    │   ├── Register.js      ← Registration page
    │   ├── Dashboard.js     ← Admin dashboard with stats
    │   ├── StudentManagement.js  ← Admin CRUD interface
    │   └── StudentProfile.js ← Student profile page
    ├── components/
    │   └── Navbar.js        ← Navigation bar component
    ├── context/
    │   ├── AuthContext.js   ← Global auth state management
    │   └── PrivateRoute.js  ← Protected route component
    └── styles/
        ├── Global.css       ← Global styles
        ├── Auth.css         ← Login/Register styles
        ├── Navbar.css       ← Navigation styles
        ├── Dashboard.css    ← Dashboard styles
        ├── StudentManagement.css  ← Management page styles
        └── Profile.css      ← Profile page styles
```

### Frontend File Descriptions

| File | Purpose |
|------|---------|
| `package.json` | React dependencies & npm scripts |
| `public/index.html` | Root HTML file |
| `index.js` | React DOM render entry point |
| `App.js` | Main component with routing & providers |
| `pages/Login.js` | Login form & authentication |
| `pages/Register.js` | Registration form for new users |
| `pages/Dashboard.js` | Admin dashboard with statistics |
| `pages/StudentManagement.js` | Student CRUD interface |
| `pages/StudentProfile.js` | Display user profile |
| `components/Navbar.js` | Navigation menu component |
| `context/AuthContext.js` | Global auth state with Context API |
| `context/PrivateRoute.js` | Protected routes for authenticated users |
| `styles/*.css` | Styling for all pages |

---

## Database Structure

### Tables Created

#### `users` Table
```sql
id (Primary Key)
name
email (Unique)
password (Hashed with bcrypt)
role (admin or student)
created_at
updated_at
```

#### `students` Table
```sql
id (Primary Key)
roll_number (Unique)
name
email (Unique)
phone
date_of_birth
gender
course
enrollment_date
created_at
updated_at
```

---

## API Endpoints

### Authentication Endpoints
```
POST   /api/auth/register     → Create new user
POST   /api/auth/login        → Authenticate & get JWT token
```

### Student Endpoints (Protected - Require JWT Token)
```
GET    /api/students          → Get all students (Admin only)
GET    /api/students/:id      → Get specific student
POST   /api/students          → Create student (Admin only)
PUT    /api/students/:id      → Update student (Admin only)
DELETE /api/students/:id      → Delete student (Admin only)
GET    /api/students/search   → Search students
GET    /api/students/stats    → Get dashboard statistics
```

---

## Key Concepts in Each File

### Backend Files Explained

**`server.js`**
- Initializes Express app
- Sets up middleware (CORS, bodyParser)
- Mounts routes
- Listens on port 5000

**`auth.js` (Middleware)**
- Extracts JWT from Authorization header
- Verifies token signature
- Checks token expiry
- Extracts user data from token

**`authController.js`**
- `register()`: Hash password, insert user to DB
- `login()`: Verify credentials, generate JWT token

**`studentController.js`**
- `getAllStudents()`: Query all students from DB
- `getStudentById()`: Query specific student
- `createStudent()`: Insert new student
- `updateStudent()`: Modify existing student
- `deleteStudent()`: Remove student
- `searchStudents()`: Query with LIKE operator
- `getDashboardStats()`: Count students & courses

### Frontend Files Explained

**`App.js`**
- Sets up React Router
- Wraps app with AuthProvider
- Defines all routes (public & protected)
- Uses PrivateRoute for protected pages

**`AuthContext.js`**
- Manages global auth state (user, token)
- Provides login/register/logout functions
- Persists auth data in localStorage
- Provides hooks for components to use auth

**`PrivateRoute.js`**
- Checks if user is authenticated
- Redirects to login if not
- Checks user role for admin routes

**`Login.js`**
- Form submission to backend
- Stores token in localStorage
- Updates AuthContext
- Redirects to dashboard

**`StudentManagement.js`**
- Fetches all students on load
- Handles form submit for CRUD
- Shows/hides modal form
- Updates table on changes

---

## Authentication Flow Step-by-Step

### User Login Process
1. User enters email & password on Login page
2. Form submitted to `POST /api/auth/login`
3. Backend queries users table
4. bcrypt compares passwords
5. JWT token generated (valid 24 hours)
6. Backend returns { token, user }
7. Frontend stores token in localStorage
8. frontend updates AuthContext
9. useEffect detects auth & redirects
10. Navbar appears with user info

### Protected Request Process
1. Component needs to fetch data
2. Token retrieved from localStorage
3. Axios request includes: `Authorization: Bearer {token}`
4. Backend middleware verifies token
5. If valid, extracts user data
6. `authorizeRole()` checks if user is admin
7. If authorized, route handler executes
8. Response sent to frontend
9. Component updates with data

---

## Environment Variables (.env)

```
PORT=5000                           # Backend server port
DB_HOST=localhost                   # MySQL server address
DB_USER=root                        # MySQL username
DB_PASSWORD=                        # MySQL password (blank = no password)
DB_NAME=student_management          # Database name
JWT_SECRET=your_super_secret...     # Secret key for JWT signing
```

**Note:** In production, change JWT_SECRET to a long random string!

---

## Dependencies Explanation

### Backend (Node.js)
- **express**: Web server framework
- **mysql2**: Database driver with Promise support
- **cors**: Enable cross-origin requests
- **jsonwebtoken**: Create/verify JWT
- **bcryptjs**: Hash passwords securely
- **dotenv**: Load .env variables
- **body-parser**: Parse JSON request bodies

### Frontend (React)
- **react**: UI library
- **react-router-dom**: Client-side routing
- **axios**: HTTP client for API calls
- **react-scripts**: Build tools (Create React App)

---

## How to Navigate the Code

### To understand Login flow:
1. Start with `frontend/src/pages/Login.js`
2. See how it calls `login()` from `AuthContext.js`
3. Check `backend/src/controllers/authController.js` for logic
4. See `backend/src/middleware/auth.js` for JWT usage

### To understand Student CRUD:
1. Start with `frontend/src/pages/StudentManagement.js`
2. See how it calls API endpoints
3. Check `backend/src/controllers/studentController.js`
4. See `backend/src/routes/studentRoutes.js` for routing

### To understand Protected Routes:
1. Check `frontend/src/App.js` for route definitions
2. See `frontend/src/context/PrivateRoute.js` for logic
3. Check `frontend/src/context/AuthContext.js` for auth state

---

## File Modification Guide

If you want to modify something:

### Add a new API endpoint?
1. Update `backend/src/controllers/`.js
2. Add route in `backend/src/routes/`.js
3. Call it from frontend component

### Add a new page?
1. Create `frontend/src/pages/NewPage.js`
2. Add route in `frontend/src/App.js`
3. Add navbar link in `frontend/src/components/Navbar.js`

### Change database fields?
1. Modify `backend/database.sql`
2. Update controller query in `backend/src/controllers/`
3. Update frontend form in `frontend/src/pages/`

### Change styling?
1. Update relevant CSS file in `frontend/src/styles/`
2. Or modify inline styles in component files

---

## Quick Reference

### Commands to Run Everything
```bash
# Terminal 1 - Backend
cd backend
npm install
npm start

# Terminal 2 - Frontend
cd frontend
npm install
npm start
```

### Database Commands
```bash
# Import database
mysql -u root -p < backend/database.sql

# Or in phpMyAdmin
# - Go to http://localhost/phpmyadmin
# - SQL tab
# - Paste database.sql content
# - Execute
```

### Common Development Tasks
```bash
# Install new package
npm install package-name

# Check for errors
npm run build

# Clear node modules
rm -r node_modules
npm install

# Kill process on port
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

---

## Summary

✅ **25+ files created**  
✅ **Complete full-stack application**  
✅ **Production-ready structure**  
✅ **Professional code organization**  
✅ **Comprehensive documentation**  

**All files are ready to use!**

Start with [QUICK_START.md](QUICK_START.md) for immediate setup instructions.

Happy coding! 🚀
