# 🎓 RankUp — AI Learning Assistant

> An intelligent, AI-powered learning companion that transforms your study materials into interactive flashcards, smart quizzes, and provides on-demand conceptual explanations.

[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)](https://mongodb.com)
[![Gemini AI](https://img.shields.io/badge/Google-Gemini_AI-4285F4?logo=google)](https://makersuite.google.com)
[![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?logo=pwa)](https://web.dev/progressive-web-apps)

---

## 🎯 What is this?

Upload your notes, PDFs, or images → RankUp uses **Google Gemini AI** to instantly generate flashcards, quizzes, and a contextual AI tutor — all tailored to your exact study material.

No more manually making flashcards. Just upload and study smarter.

---

## 💡 Why is this Useful?

| Use Case | How it Helps |
|----------|-------------|
| 📚 Students | Upload lecture notes → get instant flashcards & quizzes |
| 🧠 Exam Prep | Spaced repetition + streak tracking for retention |
| 💬 Doubt Solving | Chat with AI tutor about your specific document |
| 📱 Mobile Friendly | PWA — install on phone, study anywhere offline |
| 📊 Progress Tracking | Dashboard shows mastery, streaks, activity |

---

## ✨ Features

### 🧠 AI Capabilities (Google Gemini)
- **Auto Flashcard Generation** — Upload document → instant study cards
- **Smart Quiz Generator** — MCQs generated from your material
- **Contextual AI Chat** — Ask questions about your specific document
- **Mind Map Generator** — Visual concept maps from notes
- **Study Plan Creator** — AI-generated personalized study schedule

### 📚 Study Management
- Multi-format upload: **PDF, TXT, PNG, JPG**
- **Spaced Repetition** — Star difficult cards for priority review
- **Study Streak Tracking** — Daily streak counter
- **Progress Dashboard** — Card mastery stats and activity timeline
- **Chat History** — Saved AI conversations per document

### ⚡ Experience
- **PWA** — Installable on iOS, Android, Desktop
- **Offline Support** — Works without internet after first load
- **Glassmorphism UI** — Premium "Vibrant Sunrise" AI-themed design
- **Framer Motion** — Smooth animations throughout
- **Custom Error Pages** — 404, 500, Offline, Maintenance screens

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|-----------|---------|
| React 19.2 + Vite | UI framework |
| Tailwind CSS v4 | Styling |
| Framer Motion | Animations |
| React Router DOM | Navigation |
| Axios | API calls |
| React Markdown | Render AI responses |

### Backend
| Technology | Purpose |
|-----------|---------|
| Node.js + Express.js 5 | REST API |
| MongoDB + Mongoose | Database |
| JWT + bcryptjs | Authentication |
| Multer | File uploads |
| PDF Parse | Extract text from PDFs |
| Google Gemini AI | AI content generation |

---

## 📁 Project Structure

```
RankUp/
├── backend/
│   ├── server.js              ← Entry point
│   ├── config/                ← DB & middleware config
│   ├── controllers/           ← Auth, Documents, AI, Quizzes
│   ├── middleware/            ← JWT auth, error handling
│   ├── models/
│   │   ├── User.js
│   │   ├── Document.js
│   │   ├── Flashcard.js
│   │   ├── Quiz.js
│   │   ├── MindMap.js
│   │   ├── StudyPlan.js
│   │   └── ChatHistory.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── documentRoutes.js
│   │   ├── flashcardRoutes.js
│   │   ├── quizRoutes.js
│   │   ├── mindMapRoutes.js
│   │   ├── studyPlanRoutes.js
│   │   ├── progressRoutes.js
│   │   └── aiRoutes.js
│   └── utils/
│
└── frontend/ai-learning-assistant/
    └── src/
        ├── pages/
        │   ├── auth/          ← Login, Register
        │   ├── dashboard/     ← Home dashboard
        │   ├── documents/     ← Upload & manage docs
        │   ├── flashcards/    ← Study flashcards
        │   ├── quizzes/       ← Take quizzes
        │   ├── mind-map/      ← Visual mind maps
        │   ├── study-planner/ ← AI study schedule
        │   ├── progress/      ← Analytics
        │   ├── profile/       ← User profile
        │   └── status/        ← 404, 500, Offline pages
        ├── components/        ← Reusable UI
        ├── context/           ← AuthContext (global state)
        └── utils/             ← API helpers
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login, get JWT |
| GET | `/api/auth/profile` | Get user info |

### Documents & AI
| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/api/documents/upload` | Upload PDF/image |
| POST | `/api/flashcards/generate` | AI flashcard generation |
| POST | `/api/quizzes/generate` | AI quiz generation |
| POST | `/api/ai/chat` | Chat with AI about document |
| POST | `/api/mind-map/generate` | Generate mind map |
| GET | `/api/progress` | Get study progress stats |

---

## 🚀 How to Run Locally

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- Google Gemini API Key → [makersuite.google.com](https://makersuite.google.com/app/apikey)

### Backend Setup
```bash
cd backend
npm install

# Create .env
PORT=8000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/rankup
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
GEMINI_API_KEY=your_gemini_api_key
FRONTEND_URL=http://localhost:5173

npm run dev
# Runs at http://localhost:8000
```

### Frontend Setup (new terminal)
```bash
cd frontend/ai-learning-assistant
npm install

# Create .env
VITE_API_URL=http://localhost:8000

npm run dev
# Opens at http://localhost:5173
```

---

## 🌐 Deploy

### Render (Backend)
```bash
# render.yaml already included in project
# Connect GitHub repo to Render → auto deploy
```

### Vercel (Frontend)
```bash
cd frontend/ai-learning-assistant
npm run build
# Deploy dist/ folder to Vercel
```

---

## 🗺️ Future Plans
- 🤝 Collaborative deck sharing between users
- 📊 Advanced learning analytics with charts
- 🔊 Text-to-speech for flashcards
- 🏆 Gamification — leaderboards & achievements
- 📤 Export to Anki / PDF formats

---

<div align="center">

**Developed by Akanksha Bursu**

</div>