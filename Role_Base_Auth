# 🔐 Role-Based Authentication & Authorization (RBAC)
### Node.js · Express · MongoDB · JWT · bcrypt · MVC Architecture
 
> A complete, beginner-friendly reference guide with working code, Postman testing sequence, class questions, interview answers, and quick revision notes.
 
---
 
## 📑 Table of Contents
 
1. [Definition](#1-definition)
2. [The Problem First (Story)](#2-the-problem-first-story)
3. [Authentication vs Authorization](#3-authentication-vs-authorization)
4. [How RBAC Works](#4-how-rbac-works)
5. [Real-Life Analogies](#5-real-life-analogies)
6. [Project Setup](#6-project-setup)
7. [Folder Structure (MVC)](#7-folder-structure-mvc)
8. [Step-by-Step Code](#8-step-by-step-code)
9. [Roles and Permissions Matrix](#9-roles-and-permissions-matrix)
10. [Postman Testing Sequence](#10-postman-testing-sequence)
11. [401 vs 403 – Know the Difference](#11-401-vs-403--know-the-difference)
12. [Common Mistakes and Fixes](#12-common-mistakes-and-fixes)
13. [Security Best Practices](#13-security-best-practices)
14. [Interactive Class Questions (with Answers)](#14-interactive-class-questions-with-answers)
15. [Interview-Ready Spoken Answers](#15-interview-ready-spoken-answers)
16. [Practice Assignments](#16-practice-assignments)
17. [Quick Revision](#17-quick-revision)
---
 
## 1. Definition
 
**Role-Based Access Control (RBAC)** is a method of restricting access to parts of an application based on the **role** assigned to a user (for example `user`, `manager`, `admin`), instead of assigning permissions to each person individually.
 
- A **user** logs in (**Authentication** → "Who are you?").
- The system reads the user's **role** (e.g. `admin`).
- The system decides whether that role may use the requested route/resource (**Authorization** → "What are you allowed to do?").
In one line:
 
> **RBAC = Login proves identity. Role decides permission.**
 
---
 
## 2. The Problem First (Story)
 
Imagine you build an **Online Shop API**.
 
- Customers should **view products** and **place orders**.
- Staff managers should **add and edit products**.
- The owner (admin) should **delete products, view all users, and change roles**.
### ❌ Without RBAC
You only have a basic login. Every logged-in person can call every route.
 
```
Customer logs in  →  DELETE /api/products/123   →  ✅ Product deleted!
```
 
A normal customer just deleted your product. Disaster.
 
### ✅ With RBAC
```
Customer logs in  →  DELETE /api/products/123   →  ❌ 403 Forbidden (role "user" not allowed)
Admin logs in     →  DELETE /api/products/123   →  ✅ Deleted
```
 
**Lesson:** Logging in is not enough. We must also check *what kind of user* is logging in.
 
---
 
## 3. Authentication vs Authorization
 
| Point | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who are you?** | **What can you do?** |
| Happens | First | After authentication |
| Checks | Email + password / token | Role / permissions |
| Failure status | `401 Unauthorized` | `403 Forbidden` |
| In our code | `protect` middleware | `authorizeRoles(...)` middleware |
| Example | Showing ID at airport gate | Boarding pass decides which zone you may enter |
 
---
 
## 4. How RBAC Works
 
### Flow Diagram
 
```
 CLIENT (Postman / Browser)                      SERVER (Express)
 ─────────────────────────                       ──────────────────────────────
 1. POST /api/auth/login  ─────────────────────▶ Verify email + password (bcrypt)
                                                 Create JWT containing { id, role }
 2. Receive token         ◀───────────────────── { token: "eyJhbGciOi..." }
 
 3. GET /api/admin/dashboard
    Header: Authorization: Bearer <token> ─────▶ [protect]         verify JWT, load user
                                                 [authorizeRoles]  is user.role allowed?
                                                      │
                                      ┌───────────────┴───────────────┐
                                      ▼                               ▼
                                 ✅ allowed                      ❌ 403 Forbidden
                                 Controller runs                 Request stops
```
 
### Step-by-Step Explanation
 
1. **Register** – User signs up. Password is hashed using `bcrypt`. Role defaults to `user`.
2. **Login** – Server checks credentials and issues a **JWT** (JSON Web Token) that contains the user's `id` and `role`.
3. **Send token** – Client sends the token in the `Authorization: Bearer <token>` header on every protected request.
4. **`protect` middleware** – Verifies the token, finds the user in the database, attaches it to `req.user`.
5. **`authorizeRoles` middleware** – Compares `req.user.role` with the list of allowed roles for that route.
6. **Controller** – Runs only if both checks pass.
### Middleware Chain (Order Matters!)
 
```js
router.delete("/:id", protect, authorizeRoles("admin"), deleteUser);
//                     ▲            ▲                      ▲
//              1st: who are you?  2nd: allowed?        3rd: do the work
```
 
> If you place `authorizeRoles` **before** `protect`, `req.user` does not exist yet → server crashes.
 
---
 
## 5. Real-Life Analogies
 
### 🏢 Office Building
| Person | Access Card | Can Enter |
|---|---|---|
| Visitor | Visitor card | Reception only |
| Employee | Employee card | Reception + Office floors |
| Manager | Manager card | + Meeting rooms |
| Admin / Security Head | Master card | Everything, including server room |
 
- **Showing your face at the gate** = Authentication
- **Card decides which doors open** = Authorization (RBAC)
### 🏥 Hospital
- Receptionist → patient registration only
- Nurse → patient records (read)
- Doctor → prescribe medicine
- Hospital admin → manage staff
Nobody checks *each person's* permissions individually; the **role** decides.
 
### 🎬 Cinema
- Ticket (JWT) proves you are allowed in.
- Ticket type (role) decides: Silver / Gold / VIP lounge.
---
 
## 6. Project Setup
 
### Prerequisites
- Node.js (v18+ recommended)
- MongoDB (local or Atlas)
- Postman
### Installation
 
```bash
mkdir rbac-demo
cd rbac-demo
npm init -y
npm install express mongoose dotenv bcryptjs jsonwebtoken cors
npm install --save-dev nodemon
```
 
### `package.json` scripts
 
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "seed:admin": "node seedAdmin.js"
  }
}
```
 
### `.env`
 
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/rbac_demo
JWT_SECRET=change_this_to_a_long_random_secret_value
JWT_EXPIRES_IN=1d
```
 
> ⚠️ Never commit `.env` to Git. Add it to `.gitignore`.
 
---
 
## 7. Folder Structure (MVC)
 
```
rbac-demo/
│
├── config/
│   └── db.js                  # MongoDB connection
│
├── models/
│   └── User.js                # Model (schema with role field)
│
├── controllers/
│   ├── authController.js      # register, login, getMe
│   └── userController.js      # list users, change role, delete user
│
├── middleware/
│   ├── authMiddleware.js      # protect  (authentication)
│   └── roleMiddleware.js      # authorizeRoles (authorization)
│
├── routes/
│   ├── authRoutes.js
│   ├── userRoutes.js
│   └── dashboardRoutes.js
│
├── seedAdmin.js               # creates the first admin
├── server.js                  # entry point
├── .env
└── package.json
```
 
**MVC mapping:**
 
| Layer | Files | Job |
|---|---|---|
| **M**odel | `models/User.js` | Data shape + database |
| **V**iew | JSON responses (API) | What the client receives |
| **C**ontroller | `controllers/*` | Business logic |
| Extra | `routes/*`, `middleware/*` | URL mapping + guards |
 
---
 
## 8. Step-by-Step Code
 
### 8.1 Database Connection – `config/db.js`
 
```js
const mongoose = require("mongoose");
 
const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("✅ MongoDB connected");
  } catch (error) {
    console.error("❌ MongoDB connection failed:", error.message);
    process.exit(1); // stop the app if DB is not available
  }
};
 
module.exports = connectDB;
```
 
---
 
### 8.2 Model – `models/User.js`
 
The **role** field is the heart of RBAC.
 
```js
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
 
const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, "Name is required"],
      trim: true,
    },
    email: {
      type: String,
      required: [true, "Email is required"],
      unique: true,
      lowercase: true,
      trim: true,
    },
    password: {
      type: String,
      required: [true, "Password is required"],
      minlength: 6,
      select: false, // never return password in queries by default
    },
    role: {
      type: String,
      enum: ["user", "manager", "admin"], // only these values are allowed
      default: "user",                    // everyone starts as a normal user
    },
  },
  { timestamps: true }
);
 
// Hash the password automatically before saving
userSchema.pre("save", async function (next) {
  if (!this.isModified("password")) return next();
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});
 
// Helper method to compare entered password with hashed password
userSchema.methods.matchPassword = async function (enteredPassword) {
  return await bcrypt.compare(enteredPassword, this.password);
};
 
module.exports = mongoose.model("User", userSchema);
```
 
---
 
### 8.3 Authentication Middleware – `middleware/authMiddleware.js`
 
Answers: **"Who is making this request?"**
 
```js
const jwt = require("jsonwebtoken");
const User = require("../models/User");
 
const protect = async (req, res, next) => {
  try {
    let token;
 
    // 1. Read token from header:  Authorization: Bearer <token>
    if (
      req.headers.authorization &&
      req.headers.authorization.startsWith("Bearer")
    ) {
      token = req.headers.authorization.split(" ")[1];
    }
 
    // 2. No token = not logged in
    if (!token) {
      return res.status(401).json({
        success: false,
        message: "Not authenticated. Please login first.",
      });
    }
 
    // 3. Verify the token (throws error if invalid/expired)
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
 
    // 4. Find the user from database (so we always have fresh role data)
    const user = await User.findById(decoded.id);
 
    if (!user) {
      return res.status(401).json({
        success: false,
        message: "User belonging to this token no longer exists.",
      });
    }
 
    // 5. Attach user to request so next middleware/controller can use it
    req.user = user;
    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      message: "Invalid or expired token.",
    });
  }
};
 
module.exports = { protect };
```
 
---
 
### 8.4 Authorization Middleware – `middleware/roleMiddleware.js`
 
Answers: **"Is this user's role allowed here?"**
 
```js
// This is a "middleware factory": it RETURNS a middleware function.
// Usage: authorizeRoles("admin", "manager")
const authorizeRoles = (...allowedRoles) => {
  return (req, res, next) => {
    // req.user is set earlier by the protect middleware
    if (!req.user) {
      return res.status(401).json({
        success: false,
        message: "Not authenticated.",
      });
    }
 
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: `Access denied. Role '${req.user.role}' is not allowed to perform this action.`,
      });
    }
 
    next(); // role is allowed → continue
  };
};
 
module.exports = { authorizeRoles };
```
 
**Why a function that returns a function?**
Because Express middleware only receives `(req, res, next)`. We need to also pass the *allowed roles*, so we wrap it in an outer function that remembers them (this is called a **closure**).
 
---
 
### 8.5 Auth Controller – `controllers/authController.js`
 
```js
const jwt = require("jsonwebtoken");
const User = require("../models/User");
 
// Helper: create a signed JWT containing id and role
const generateToken = (user) => {
  return jwt.sign(
    { id: user._id, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRES_IN || "1d" }
  );
};
 
// @desc    Register a new user
// @route   POST /api/auth/register
// @access  Public
exports.register = async (req, res) => {
  try {
    // 🔒 SECURITY: we intentionally IGNORE any "role" sent by the client.
    // Otherwise anyone could register themselves as admin!
    const { name, email, password } = req.body;
 
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({
        success: false,
        message: "Email already registered.",
      });
    }
 
    const user = await User.create({ name, email, password }); // role = "user" (default)
 
    res.status(201).json({
      success: true,
      message: "Registered successfully.",
      token: generateToken(user),
      user: { id: user._id, name: user.name, email: user.email, role: user.role },
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};
 
// @desc    Login user
// @route   POST /api/auth/login
// @access  Public
exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;
 
    if (!email || !password) {
      return res.status(400).json({
        success: false,
        message: "Please provide email and password.",
      });
    }
 
    // select("+password") because password has select:false in the schema
    const user = await User.findOne({ email }).select("+password");
 
    if (!user || !(await user.matchPassword(password))) {
      // Same message for both cases so attackers can't guess which emails exist
      return res.status(401).json({
        success: false,
        message: "Invalid email or password.",
      });
    }
 
    res.status(200).json({
      success: true,
      message: "Login successful.",
      token: generateToken(user),
      user: { id: user._id, name: user.name, email: user.email, role: user.role },
    });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};
 
// @desc    Get current logged-in user
// @route   GET /api/auth/me
// @access  Private (any logged-in user)
exports.getMe = async (req, res) => {
  res.status(200).json({ success: true, user: req.user });
};
```
 
---
 
### 8.6 User Controller – `controllers/userController.js`
 
```js
const User = require("../models/User");
 
// @desc    Get all users
// @route   GET /api/users
// @access  Admin, Manager
exports.getAllUsers = async (req, res) => {
  try {
    const users = await User.find();
    res.status(200).json({ success: true, count: users.length, users });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};
 
// @desc    Change a user's role
// @route   PATCH /api/users/:id/role
// @access  Admin only
exports.updateUserRole = async (req, res) => {
  try {
    const { role } = req.body;
    const allowed = ["user", "manager", "admin"];
 
    if (!allowed.includes(role)) {
      return res.status(400).json({
        success: false,
        message: `Role must be one of: ${allowed.join(", ")}`,
      });
    }
 
    const user = await User.findByIdAndUpdate(
      req.params.id,
      { role },
      { new: true, runValidators: true }
    );
 
    if (!user) {
      return res.status(404).json({ success: false, message: "User not found." });
    }
 
    res.status(200).json({ success: true, message: "Role updated.", user });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};
 
// @desc    Delete a user
// @route   DELETE /api/users/:id
// @access  Admin only
exports.deleteUser = async (req, res) => {
  try {
    // Extra safety: an admin should not delete their own account by mistake
    if (req.params.id === req.user.id) {
      return res.status(400).json({
        success: false,
        message: "You cannot delete your own account.",
      });
    }
 
    const user = await User.findByIdAndDelete(req.params.id);
 
    if (!user) {
      return res.status(404).json({ success: false, message: "User not found." });
    }
 
    res.status(200).json({ success: true, message: "User deleted." });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};
```
 
---
 
### 8.7 Routes
 
**`routes/authRoutes.js`**
 
```js
const express = require("express");
const router = express.Router();
const { register, login, getMe } = require("../controllers/authController");
const { protect } = require("../middleware/authMiddleware");
 
router.post("/register", register);   // public
router.post("/login", login);         // public
router.get("/me", protect, getMe);    // any logged-in user
 
module.exports = router;
```
 
**`routes/userRoutes.js`**
 
```js
const express = require("express");
const router = express.Router();
const {
  getAllUsers,
  updateUserRole,
  deleteUser,
} = require("../controllers/userController");
const { protect } = require("../middleware/authMiddleware");
const { authorizeRoles } = require("../middleware/roleMiddleware");
 
// Apply protect to ALL routes in this file
router.use(protect);
 
router.get("/", authorizeRoles("admin", "manager"), getAllUsers);
router.patch("/:id/role", authorizeRoles("admin"), updateUserRole);
router.delete("/:id", authorizeRoles("admin"), deleteUser);
 
module.exports = router;
```
 
**`routes/dashboardRoutes.js`**
 
```js
const express = require("express");
const router = express.Router();
const { protect } = require("../middleware/authMiddleware");
const { authorizeRoles } = require("../middleware/roleMiddleware");
 
// Any logged-in user
router.get("/user", protect, (req, res) => {
  res.json({ message: `Welcome ${req.user.name}, this is the USER dashboard.` });
});
 
// Manager and Admin
router.get("/manager", protect, authorizeRoles("manager", "admin"), (req, res) => {
  res.json({ message: `Welcome ${req.user.name}, this is the MANAGER dashboard.` });
});
 
// Admin only
router.get("/admin", protect, authorizeRoles("admin"), (req, res) => {
  res.json({ message: `Welcome ${req.user.name}, this is the ADMIN dashboard.` });
});
 
module.exports = router;
```
 
---
 
### 8.8 Server Entry Point – `server.js`
 
```js
const express = require("express");
const dotenv = require("dotenv");
const cors = require("cors");
const connectDB = require("./config/db");
 
dotenv.config();   // load .env variables
connectDB();       // connect to MongoDB
 
const app = express();
 
app.use(cors());
app.use(express.json()); // parse JSON request body
 
// Routes
app.use("/api/auth", require("./routes/authRoutes"));
app.use("/api/users", require("./routes/userRoutes"));
app.use("/api/dashboard", require("./routes/dashboardRoutes"));
 
// Health check
app.get("/", (req, res) => res.send("RBAC API is running 🚀"));
 
// 404 handler
app.use((req, res) => {
  res.status(404).json({ success: false, message: "Route not found." });
});
 
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`🚀 Server running on port ${PORT}`));
```
 
---
 
### 8.9 Create the First Admin – `seedAdmin.js`
 
Because `/register` always creates a normal `user`, we need a safe way to create the **first admin**.
 
```js
const dotenv = require("dotenv");
dotenv.config();
 
const mongoose = require("mongoose");
const User = require("./models/User");
 
const seedAdmin = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
 
    const exists = await User.findOne({ email: "admin@example.com" });
    if (exists) {
      console.log("Admin already exists.");
      return process.exit(0);
    }
 
    await User.create({
      name: "Super Admin",
      email: "admin@example.com",
      password: "Admin@123",   // change after first login!
      role: "admin",
    });
 
    console.log("✅ Admin created: admin@example.com / Admin@123");
    process.exit(0);
  } catch (error) {
    console.error(error.message);
    process.exit(1);
  }
};
 
seedAdmin();
```
 
Run it once:
 
```bash
npm run seed:admin
npm run dev
```
 
---
 
## 9. Roles and Permissions Matrix
 
| Route | Method | Public | user | manager | admin |
|---|---|:---:|:---:|:---:|:---:|
| `/api/auth/register` | POST | ✅ | ✅ | ✅ | ✅ |
| `/api/auth/login` | POST | ✅ | ✅ | ✅ | ✅ |
| `/api/auth/me` | GET | ❌ | ✅ | ✅ | ✅ |
| `/api/dashboard/user` | GET | ❌ | ✅ | ✅ | ✅ |
| `/api/dashboard/manager` | GET | ❌ | ❌ | ✅ | ✅ |
| `/api/dashboard/admin` | GET | ❌ | ❌ | ❌ | ✅ |
| `/api/users` | GET | ❌ | ❌ | ✅ | ✅ |
| `/api/users/:id/role` | PATCH | ❌ | ❌ | ❌ | ✅ |
| `/api/users/:id` | DELETE | ❌ | ❌ | ❌ | ✅ |
 
---
 
## 10. Postman Testing Sequence
 
> Base URL: `http://localhost:5000`
> Tip: Create a Postman **Environment** with variables `baseUrl`, `userToken`, `managerToken`, `adminToken`.
 
### Test 1 – Register a normal user
- **POST** `{{baseUrl}}/api/auth/register`
- Body → raw → JSON:
```json
{
  "name": "Ravi User",
  "email": "ravi@example.com",
  "password": "123456"
}
```
- ✅ Expected: `201 Created`, `role: "user"`. Copy the `token` → save as `userToken`.
### Test 2 – Try to cheat (register as admin)
- **POST** `{{baseUrl}}/api/auth/register`
```json
{
  "name": "Hacker",
  "email": "hacker@example.com",
  "password": "123456",
  "role": "admin"
}
```
- ✅ Expected: `201 Created` but `role: "user"` (our server ignored the role field).
### Test 3 – Login as admin
- **POST** `{{baseUrl}}/api/auth/login`
```json
{
  "email": "admin@example.com",
  "password": "Admin@123"
}
```
- ✅ Expected: `200 OK`, `role: "admin"`. Save token as `adminToken`.
### Test 4 – Access protected route WITHOUT token
- **GET** `{{baseUrl}}/api/auth/me` (no Authorization header)
- ✅ Expected: `401 Unauthorized`.
### Test 5 – Access with token
- **GET** `{{baseUrl}}/api/auth/me`
- Authorization tab → **Bearer Token** → paste `userToken`
- ✅ Expected: `200 OK` with user details.
### Test 6 – User tries admin dashboard (should FAIL)
- **GET** `{{baseUrl}}/api/dashboard/admin`
- Bearer Token = `userToken`
- ✅ Expected: `403 Forbidden` – "Role 'user' is not allowed…"
### Test 7 – Admin opens admin dashboard (should PASS)
- **GET** `{{baseUrl}}/api/dashboard/admin`
- Bearer Token = `adminToken`
- ✅ Expected: `200 OK`.
### Test 8 – Admin lists all users
- **GET** `{{baseUrl}}/api/users`
- Bearer Token = `adminToken`
- ✅ Expected: `200 OK` with user list. Copy Ravi's `_id`.
### Test 9 – Admin promotes Ravi to manager
- **PATCH** `{{baseUrl}}/api/users/<RAVI_ID>/role`
- Bearer Token = `adminToken`
```json
{ "role": "manager" }
```
- ✅ Expected: `200 OK`, role updated.
### Test 10 – Login again as Ravi and test manager route
- **POST** `/api/auth/login` as Ravi → save as `managerToken`
- **GET** `/api/dashboard/manager` with `managerToken` → ✅ `200 OK`
- **GET** `/api/dashboard/admin` with `managerToken` → ❌ `403 Forbidden`
### Test 11 – Manager tries to delete a user (should FAIL)
- **DELETE** `{{baseUrl}}/api/users/<ANY_ID>`
- Bearer Token = `managerToken`
- ✅ Expected: `403 Forbidden`.
### Test 12 – Admin deletes a user
- **DELETE** `{{baseUrl}}/api/users/<HACKER_ID>`
- Bearer Token = `adminToken`
- ✅ Expected: `200 OK`, "User deleted."
### Test 13 – Invalid / tampered token
- **GET** `/api/auth/me` with Bearer Token = `abc.def.ghi`
- ✅ Expected: `401 Unauthorized` – "Invalid or expired token."
### Postman Results Cheat-Sheet
 
| # | Who | Route | Expected |
|---|---|---|---|
| 1 | Public | Register | 201 |
| 2 | Public | Register with role=admin | 201 but role = user |
| 3 | Admin | Login | 200 |
| 4 | None | /me | 401 |
| 5 | User | /me | 200 |
| 6 | User | /dashboard/admin | 403 |
| 7 | Admin | /dashboard/admin | 200 |
| 8 | Admin | GET /users | 200 |
| 9 | Admin | PATCH role | 200 |
| 10 | Manager | /dashboard/manager → 200, /dashboard/admin → 403 | ✔ |
| 11 | Manager | DELETE user | 403 |
| 12 | Admin | DELETE user | 200 |
| 13 | Fake token | /me | 401 |
 
---
 
## 11. 401 vs 403 – Know the Difference
 
| Status | Name | Meaning | Analogy |
|---|---|---|---|
| **401** | Unauthorized (really means *unauthenticated*) | "I don't know who you are." | Guard says: "Show your ID card." |
| **403** | Forbidden | "I know who you are, but you can't enter here." | Guard says: "You have a visitor card; this floor is for staff." |
 
```
No token / bad token      →  401
Valid token, wrong role   →  403
```
 
---
 
## 12. Common Mistakes and Fixes
 
| # | Mistake | Problem | Fix |
|---|---|---|---|
| 1 | Accepting `role` from `req.body` in `/register` | Anyone becomes admin | Ignore role on register; set default `user` |
| 2 | Using `authorizeRoles` before `protect` | `req.user` is undefined → crash | Always `protect` first |
| 3 | Storing plain-text passwords | Data leak risk | Hash with `bcrypt` |
| 4 | Hard-coding `JWT_SECRET` in code | Secret exposed on GitHub | Use `.env` |
| 5 | Hiding buttons in frontend only | Users can still call API | **Always enforce on the server** |
| 6 | Forgetting `Bearer ` prefix | Token not read | Header: `Authorization: Bearer <token>` |
| 7 | Returning password in responses | Sensitive data leak | `select: false` on password field |
| 8 | Trusting role only from token | Old token keeps old role after demotion | Load user from DB in `protect` (we do this) |
| 9 | Giving different errors for wrong email vs wrong password | Helps attackers enumerate emails | Use one generic message |
| 10 | `app.use(express.json())` missing | `req.body` is undefined | Add it before routes |
 
---
 
## 13. Security Best Practices
 
1. **Principle of Least Privilege** – give each role only the access it truly needs.
2. **Never trust the client** – frontend checks are for UX; backend checks are for security.
3. **Hash passwords** with `bcrypt` (salt rounds 10–12).
4. **Use a strong, long `JWT_SECRET`** and keep it in environment variables.
5. **Set token expiry** (`1d`, `1h`) and consider refresh tokens for production.
6. **Rate-limit login** routes (e.g. `express-rate-limit`) to prevent brute force.
7. **Use HTTPS** in production so tokens are not stolen in transit.
8. **Protect role-changing endpoints** very strictly (admin only).
9. **Log admin actions** (who changed what role and when) for auditing.
10. **Validate input** (e.g. with `express-validator` or `joi`).
11. **Use `helmet`** for secure HTTP headers.
---
 
## 14. Interactive Class Questions (with Answers)
 
### Q1. What is the difference between Authentication and Authorization?
**Answer:** Authentication verifies **who** you are (login with email/password or token). Authorization decides **what** you are allowed to do after you are identified (based on role/permissions). Authentication always comes first. *Analogy:* Showing your ID at the airport is authentication; your boarding pass deciding which lounge you can enter is authorization.
 
---
 
### Q2. Why do we use `enum` for the `role` field in the schema?
**Answer:** `enum` restricts the field to a fixed list of valid values (`user`, `manager`, `admin`). If someone tries to save `role: "superhero"`, Mongoose throws a validation error. This prevents typos and invalid roles from entering the database.
 
---
 
### Q3. Why must we ignore `role` in the register API?
**Answer:** If the server accepted `role` from the request body, any hacker could send `"role": "admin"` and instantly become an administrator. Roles that give higher power must be assigned only by a trusted source — a seed script or an existing admin.
 
---
 
### Q4. Why does `authorizeRoles` return another function?
**Answer:** Express middleware must have the signature `(req, res, next)`. We also need to pass allowed roles like `authorizeRoles("admin")`. So the outer function takes the roles and **returns** the real middleware, which remembers the roles through a **closure**.
 
---
 
### Q5. What happens if we swap the order: `authorizeRoles("admin"), protect`?
**Answer:** `authorizeRoles` runs first, but `req.user` has not been set yet (it is set by `protect`). The code reads `req.user.role` on `undefined` and fails. In our code we guard against that with a 401 response, but the correct order is always **`protect` → `authorizeRoles` → controller**.
 
---
 
### Q6. What is stored inside the JWT and is it safe?
**Answer:** We store `id` and `role` in the payload. A JWT is **signed**, not **encrypted** — anyone can read (decode) the payload, but nobody can modify it without knowing the secret (the signature would break). So: **never put passwords or sensitive data inside a JWT.**
 
---
 
### Q7. Why do we fetch the user from the database in `protect` when the token already has the role?
**Answer:** Because the token may be *old*. If an admin demoted a user from `manager` to `user` an hour ago, the old token still says `manager`. Fetching from the database gives the **current** role and also detects deleted accounts.
 
---
 
### Q8. When do we return 401 and when 403?
**Answer:** `401` → the user is not authenticated (no token, invalid token, expired token). `403` → the user is authenticated but their role is not permitted for this action.
 
---
 
### Q9. Is hiding the "Delete" button in React enough to protect the delete feature?
**Answer:** **No.** Anyone can open Postman or the browser console and call the API directly. Frontend hiding improves user experience; **only backend authorization provides security.**
 
---
 
### Q10. What does `select: false` do on the password field?
**Answer:** It tells Mongoose not to include `password` in query results by default. This prevents accidental leaks in API responses. When we really need it (during login), we explicitly use `.select("+password")`.
 
---
 
### Q11. How would you give a `manager` access to only their own team's data?
**Answer:** Role checks alone are not enough. This needs **resource-level (ownership) checks**: after `authorizeRoles("manager")`, the controller also verifies that the requested record belongs to the manager's team (for example `if (resource.team !== req.user.team) return 403`). That combines RBAC with ownership rules.
 
---
 
### Q12. What is the difference between RBAC and permission-based access control?
**Answer:** In RBAC, the app checks the **role** ("is user an admin?"). In permission-based control, the app checks **specific permissions** ("does user have `product:delete`?"). Roles are simpler; permissions are more flexible. Often roles are mapped to lists of permissions.
 
---
 
## 15. Interview-Ready Spoken Answers
 
### 🎤 "What is RBAC?"
> "RBAC stands for Role-Based Access Control. Instead of giving permissions to every user individually, we assign each user a role such as user, manager or admin, and the application decides what that user can access based on the role. In my Node.js projects I store the role in the user model, include it in the JWT, and use a middleware like `authorizeRoles('admin')` after the authentication middleware to protect routes."
 
### 🎤 "How did you implement RBAC in Express?"
> "I created a User model with a role field using an enum. On login, I generate a JWT with the user's id and role. A `protect` middleware verifies the token and attaches the user to `req.user`. Then a second middleware called `authorizeRoles` receives the allowed roles, compares them with `req.user.role`, and either calls `next()` or returns a 403 Forbidden response. On routes, I chain them like `protect`, then `authorizeRoles('admin')`, then the controller."
 
### 🎤 "Authentication vs Authorization?"
> "Authentication answers 'who are you?' and is done through login credentials or tokens. Authorization answers 'what are you allowed to do?' and is done through roles or permissions. Authentication failing returns 401; authorization failing returns 403."
 
### 🎤 "How do you prevent privilege escalation?"
> "I never accept the role from the client during registration. New users always get the default `user` role. Only an admin-protected endpoint can change roles, and I always enforce checks on the backend, not just the frontend. I also fetch the user from the database on every request so role changes apply immediately."
 
### 🎤 "What are the limitations of RBAC?"
> "RBAC can become rigid when you have many fine-grained rules, causing 'role explosion'. It also cannot handle ownership rules by itself — for example, 'a user can edit only their own post'. For those, I combine RBAC with ownership checks or move to permission-based or attribute-based access control."
 
### 🎤 "Where do you store the JWT on the client?"
> "Common options are HTTP-only cookies or memory/localStorage. HTTP-only secure cookies are safer against XSS because JavaScript cannot read them, but they need CSRF protection. For learning and API testing, we send it in the Authorization header as a Bearer token."
 
---
 
## 16. Practice Assignments
 
1. **Add a `moderator` role** that can read all users but cannot change roles or delete anyone. Update the matrix and test in Postman.
2. **Create a `Product` model** with `createdBy`. Allow:
   - `user` → view products
   - `manager` → create/update products
   - `admin` → delete products
3. **Ownership rule:** A `manager` can update only products created by themselves; an `admin` can update any.
4. **Add rate limiting** to `/api/auth/login` using `express-rate-limit`.
5. **Add a logout-all feature** by storing `tokenVersion` in the user and including it in the JWT.
6. **Convert roles to permissions**: create a map such as
```js
const permissions = {
  user: ["product:read"],
  manager: ["product:read", "product:create", "product:update"],
  admin: ["product:read", "product:create", "product:update", "product:delete"],
};
```
   and write a `checkPermission("product:delete")` middleware.
 
---
 
## 17. Quick Revision
 
### One-Minute Summary
- **RBAC** = restrict access using **roles**.
- **Authentication** = who you are → `protect` → **401** on failure.
- **Authorization** = what you can do → `authorizeRoles` → **403** on failure.
- Role is stored in the **User model** (`enum`, `default: "user"`).
- Token = **JWT** with `{ id, role }`, sent as `Authorization: Bearer <token>`.
- Order: **`protect` → `authorizeRoles(...)` → controller**.
- Never trust role from `req.body` on register.
- Frontend hiding ≠ security. **Backend enforces.**
### Flash Cards
 
| Question | Answer |
|---|---|
| Which middleware runs first? | `protect` |
| Which status for missing token? | `401` |
| Which status for wrong role? | `403` |
| Where is the role stored? | User schema in MongoDB (+ JWT payload) |
| Which library hashes passwords? | `bcryptjs` |
| Which library creates tokens? | `jsonwebtoken` |
| How to send the token? | `Authorization: Bearer <token>` |
| How does the first admin get created? | Seed script or database update |
| Why `select: false` on password? | Prevent accidental leak |
| Can JWT payload be read by anyone? | Yes (signed, not encrypted) |
 
### Memory Trick
 
```
P → A → C
Protect → Authorize → Controller
```
 
> **"First prove who you are, then prove you're allowed, then do the work."**
 
---
 
## ✅ Final Checklist
 
- [ ] Installed dependencies and created `.env`
- [ ] `User` model has `role` with `enum` and `default`
- [ ] Password hashed with bcrypt
- [ ] `protect` middleware verifies JWT
- [ ] `authorizeRoles` middleware created
- [ ] Register ignores `role` from client
- [ ] First admin created via seed script
- [ ] Routes protected in the correct order
- [ ] All 13 Postman tests pass
- [ ] `.env` added to `.gitignore`
---
 
*Happy Coding! 🚀 — Keep practicing: build, break, and fix.*
 
