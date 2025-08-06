# 💼 workMU – Job Portal Application

**workMU** is a full-stack **Job Portal web application** built with the **MERN stack** (MongoDB, Express.js, React, Node.js). It connects job seekers with employment opportunities and provides employers with tools to post job openings and manage applications.

This was built as a large-scale personal project to practice real-world application structure, authentication, and form handling.

---

## 🚀 Features

- 🔎 Browse and search job listings
- 📝 User registration and login (job seekers & employers)
- 💼 Post new job listings (for employers)
- 📄 Apply for jobs (for job seekers)
- 📬 Manage job applications
- 🔐 Secure password handling with **bcryptjs**

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Formik & Yup (form handling and validation)
- react-bootstrap (UI components)
- react-router-dom (routing)

### Backend
- Node.js
- Express.js
- MongoDB (via Mongoose)
- bcryptjs (for password hashing)

---

## 📁 Project Structure

```
workMU/
├── job-frontend/      # React frontend
└── job-backend/       # Node/Express backend
```

---

## ⚙️ Setup Instructions

### Prerequisites

- Node.js and npm
- MongoDB (local or cloud)
- `.env` files in both frontend and backend directories

### 1. Clone the repository

```bash
git clone https://github.com/your-username/workMU.git
cd workMU
```

### 2. Install dependencies

#### Backend

```bash
cd job-backend
npm install
npm start
```

#### Frontend

```bash
cd ../job-frontend
npm install
npm start
```

> ⚠️ Make sure MongoDB is running and `.env` files are correctly configured.

---

## 🔐 Environment Variables

In the `job-backend` and `job-frontend` directories, create `.env` files with the required environment variables. For example:

**job-backend/.env**
```
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
```

**job-frontend/.env**
```
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🎥 Demo (Quick Preview)

![workMU Demo](./assets/demo.gif)

