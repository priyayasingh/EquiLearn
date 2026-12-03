<div align="center">
  <img src="assets/EquiLearn_%20Learning%20Without%20Barriers.png" width="100%" alt="EquiLearn Banner">
</div>  

# 🎓 EquiLearn – Inclusive Learning Content Tool

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

<div align="center">

### Making Learning Accessible to Everyone.

An inclusive learning platform that transforms educational documents into personalized, accessible learning experiences.

[🌐 Live Demo](https://equi-learn-three.vercel.app)

</div>

---

## 🌟 About the Project

EquiLearn is an inclusive learning platform designed to make educational content accessible to learners with different learning needs.

It transforms textbooks, lecture notes, and study materials into accessible reading experiences through specialized learning modes, interactive quizzes, keyword assistance, and learning progress tracking.

The platform focuses on making education more inclusive, understandable, and engaging.

## ✨ Key Features

### 📚 1. Digital Reading Room
- Upload PDF, DOCX, and TXT documents.
- Drag-and-drop document upload.
- Sample lessons for quick demonstrations.
- Reading time and document progress indicators.

### 🧠 2. Four Accessibility Modes

| Mode | Features |
|---|---|
| 📘 Dyslexia-Friendly | Readable typography, spacing and reading ruler |
| 🎯 ADHD-Friendly | Bite-sized content, focus blocks and study timer |
| 👁️ Low-Vision | High contrast, adjustable text and text-to-speech |
| 💡 Plain Language | Simplified vocabulary and easier explanations |

### 🔍 3. Keyword Assistance
- Extract important keywords from documents.
- Identify core themes and concepts.
- View contextual definitions.
- Search and filter extracted terms.

### 📝 4. Interactive Quiz Generation
- Generate questions from uploaded documents.
- Multiple-choice questions.
- True/False questions.
- Fill-in-the-blank questions.
- Instant feedback and performance scores.

### 📊 5. Learning Dashboard
- Track documents studied.
- Monitor quiz performance.
- View learning progress.
- Track learning streaks and study activity.

### 🔐 6. Content Preservation
- Check whether important numbers and dates are preserved.
- Maintain formulas and named entities.
- Calculate content preservation scores.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React 18, JavaScript |
| Build Tool | Vite |
| Backend | Python, Flask |
| Database | SQLite |
| Document Processing | PyPDF, python-docx |
| API Communication | REST API, Flask-CORS |
| Version Control | Git, GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

---

## 🏗️ Project Architecture

```text
                 USER
                   |
                   v
          REACT FRONTEND
              (Vercel)
                   |
                   v
             REST API
                   |
                   v
           FLASK BACKEND
              (Render)
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Document  Learning  Quiz
      Processing   Modes   Engine
          |        |        |
          +--------+--------+
                   |
                   v
              SQLITE DB
                   |
                   v
          LEARNING DASHBOARD
```

---

## 📸 Application Screenshots

Add screenshots of your actual application here.

| Application Section | Screenshot |
|---|---|
| Dashboard | `screenshots/dashboard.png` |
| Document Upload | `screenshots/upload.png` |
| Accessibility Modes | `screenshots/learning-modes.png` |
| Quiz Interface | `screenshots/quiz.png` |
| Learning Progress | `screenshots/progress.png` |

---

## 🚀 Live Deployment

**Frontend:** [EquiLearn – Live Website](https://equi-learn-three.vercel.app)

**Backend:** [EquiLearn API](https://equilearn-p0dn.onrender.com/api/health)

---

## 💻 Run Locally

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/priyayasingh/EquiLearn.git
```

```bash
cd EquiLearn
```

### 2. Set Up the Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The backend runs at:

`http://127.0.0.1:5000`

### 3. Set Up the Frontend

Open another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the local frontend URL displayed in your terminal.

---

## 🎯 Project Objectives

- Make educational content more accessible.
- Support learners with different reading preferences.
- Improve comprehension through simplified learning modes.
- Encourage active learning through interactive quizzes.
- Help learners monitor their study progress.

---

## 🔮 Future Enhancements

- AI-powered personalized explanations.
- Support for additional Indian languages.
- Voice-based learning assistance.
- More interactive learning activities.
- Advanced learning analytics.
- Expanded accessibility features.

---

## 👩‍💻 Developed By

**Priya Singh, Preet Bhagat and Riddhima Dwivedi**

Computer Science and Engineering Student

Built with ❤️ to make learning more inclusive.

---

<div align="center">

### 💜 EquiLearn

**Learn Without Limits. Learn Without Barriers.**

</div>
