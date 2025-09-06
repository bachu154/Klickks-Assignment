# 🔐 Login & Logout Flow – React.js + Node.js + SQLite

This project implements a **simple authentication system** with user registration, login, session handling, logout, and a protected dashboard.

---

## 🚀 Features
- Register with email & password (bcrypt-hashed).
- Login and authenticate using sessions (cookie-based).
- Stay logged in until logout (express-session + SQLite store).
- Logout clears session & redirects to login.
- Protected `/dashboard` route (middleware).
- Frontend validation: email format + password length.
- Prevents duplicate email registration.

---

## 🛠 Tech Stack
- **Frontend:** React.js + Axios  
- **Backend:** Node.js + Express.js  
- **Database:** SQLite (`users.db`)  
- **Auth:** bcrypt, express-session, cookie-parser  

---

## 📂 Project Structure

project-root/
├── backend/
│   ├── server.js              # Express server setup
│   ├── db.js                  # SQLite database configuration
│   ├── routes/
│   │   └── auth.js            # Authentication routes
│   ├── middleware/
│   │   └── auth.js            # Authentication middleware
│   └── package.json           # Backend dependencies
├── frontend/
│   ├── src/
│   │   ├── App.js             # Main React app with routing
│   │   ├── index.js           # React app entry point
│   │   ├── App.css            # Application styles
│   │   └── components/
│   │       ├── Login.js       # Login form component
│   │       ├── Register.js    # Registration form component
│   │       └── Dashboard.js   # Protected dashboard component
│   ├── public/
│   │   └── index.html         # HTML template
│   └── package.json           # Frontend dependencies
└── README.md      

---

## ⚙️ Setup & Run

### Backend

cd backend

npm install

node server.js

### Frontend

cd frontend

npm install

npm start

---

🗄 Database

Auto-created SQLite DB: users.db

Table: users(id, email UNIQUE, password HASHED)

---

🔒 Authentication Flow

Register → credentials saved (hashed).

Login → bcrypt compare + session created.

Access /dashboard → only if logged in.

Logout → session destroyed, redirect to login.

---

🌐 Deployment

Frontend: Vercel / Netlify

Backend: Render / Heroku / Railway

Update API base URL in frontend for production.

---

🎥 Deliverables

📂 GitHub Repo (source code)

🌍 Deployed Link (working app)

🎬 Screen Recording (Register → Login → Dashboard → Logout flow)

---

✅ Checklist

 React.js frontend

 Node.js backend

 SQLite DB

 bcrypt password hashing

 Session handling + cookies

 Logout implemented

 Protected /dashboard route

 README with setup instructions
