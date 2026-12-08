# Online Coding Platform:CodingArena 

A full-stack coding platform inspired by LeetCode where users can practice Data Structures & Algorithms problems, run and submit code, get AI-powered help, and watch video editorials.

Frontend:"http://localhost:5173"

Backend API:"https://leetcodeplatform.onrender.com"

---

## ✨ Features

- 🔐 User Authentication (Signup / Login / Logout)
- 📝 Browse & filter coding problems (Difficulty, Tags, Solved status)
- 💻 In-browser code editor (Monaco Editor) with support for **JavaScript, Java & C++**
- ▶️ Run code against sample test cases
- 📤 Submit code against hidden test cases (powered by Judge0)
- 📊 Submission history for each problem
- 🤖 AI Doubt Solver (powered by Google Gemini)
- 🎥 Video Editorials for problems
- 🛠️ Admin Panel
  - Create / Update / Delete problems
  - Upload & manage solution videos
- 📱 Responsive UI with dark theme support

---

## 🛠️ Tech Stack

### Frontend
- React 19 + Vite
- Tailwind CSS + DaisyUI
- Redux Toolkit
- Monaco Editor
- React Router
- Axios
- React Hook Form + Zod

### Backend
- Node.js + Express
- MongoDB + Mongoose
- Redis (token blacklisting)
- JWT Authentication
- Judge0 (code execution)
- Google Gemini AI
- Cloudinary (video storage)

---

## 📁 Project Structure
LeetcodePlatform/
├── frontend/          # React + Vite application
└── backend/           # Node.js + Express API
text---
CLOUDINARY_API_KEY
CLOUDINARY_API_SECRET
