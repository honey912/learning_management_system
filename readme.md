# 📚 Learning Management System (LMS)

A **MERN-based Learning Management System (LMS)**  
It provides interactive courses, live classes, quizzes, assignments, and personalized dashboards for students, teachers, and admins.  

---

## 🚀 Features

### 👩‍🎓 Student
- JWT Authentication (Signup/Login).  
- Browse & enroll in courses.  
- Recorded lectures, PDFs, notes access.  
- **Live Classes** with auto-recording.  
- **Notifications** (class reminders, assignments, results).  
- Auto-save progress in classes.  
- Quizzes & assignments with results.  
- Personalized dashboard & progress tracking.  

### 👨‍🏫 Teacher
- Create/manage courses.  
- Schedule **live classes** with auto-save.  
- Upload quizzes & assignments.  
- Send targeted notifications to students.  
- Track student performance & analytics.  

### ⚙️ Admin
- Manage users (students/teachers).  
- Approve/reject courses.  
- Monitor live classes & activities.  
- Handle subscriptions/payments.  
- Generate system analytics & reports.  

---

## 🏗️ Project Structure

LMS-Website/
│
├── frontend/               # React frontend
│   ├── components/         # Reusable UI
│   ├── pages/              # Pages (Home, Courses, Dashboard, etc.)
│   ├── context/            # Context API / Redux
│   ├── services/           # API integration
│   ├── utils/              # Helper functions
│   └── App.js
│
├── backend/                # Node.js + Express backend
│   ├── models/             # MongoDB models (User, Course, Quiz, Notification, LiveClass)
│   ├── routes/             # API routes
│   ├── controllers/        # Controllers (Auth, Course, Quiz, LiveClass, Notification)
│   ├── middleware/         # Auth/JWT middleware
│   ├── config/             # DB config, dotenv
│   └── server.js
│
├── database/               # MongoDB schema + seed data
│
├── README.md               # Documentation
└── package.json


## Tech Stack

Frontend: React.js, Tailwind CSS, Redux Toolkit
Backend: Node.js, Express.js
Database: MongoDB (Mongoose ODM)
Authentication: JWT, bcrypt
Real-Time Features: WebSockets (Socket.IO), WebRTC (for live classes)
Notifications: Firebase Cloud Messaging (FCM) or Socket.io real-time alerts
Video/Live Classes: Zoom SDK / Jitsi / Agora / WebRTC
Payments (Optional): Razorpay / Stripe
Deployment: Vercel (frontend), Render/AWS/Heroku (backend), MongoDB Atlas

## Notification System

Student Notifications

Class reminders (10 mins before).

New course enrollment confirmation.

Assignment submission deadlines.

Quiz results & feedback.

Teacher Notifications

Live class scheduled successfully.

Student doubts in discussion forum.

Performance report of their class.

Admin Notifications

New teacher/course approval requests.

System health alerts.

Subscription/payment reports.

## Live Classes Flow

Teacher schedules a live class (time + topic).

Students get notified & reminder before class.

Students join via embedded player (WebRTC/Zoom).

Class is auto-recorded & saved for replay.

Student progress (watched %, notes taken) auto-saved.

## Future Enhancements

AI-powered recommendation system (suggest courses based on performance).

Gamification (leaderboard, badges, streaks).

Doubt solving with AI assistant.

Multi-language support (English/Hindi/Regional).

Mobile app with React Native.
