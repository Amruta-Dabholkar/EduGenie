# 🧞 EduGenie — AI Study Companion

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)
![Flask](https://img.shields.io/badge/Flask-3.0-black?style=flat&logo=flask)
![Groq](https://img.shields.io/badge/Groq-GPT--OSS_120B-orange?style=flat)
![MySQL](https://img.shields.io/badge/MySQL-TiDB_Cloud-blue?style=flat&logo=mysql)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat)

> An AI-powered web application that turns a textbook PDF into an interactive study experience, with summaries, MCQ quizzes and a doubt solver.

**Live demo:** https://edugenie-hiw6.onrender.com (the first load can take about a minute on the free plan)

---

## 📸 Screenshots
### 🏠 Home Page
![Home](screenshots/home.png)

### ✨ Features
![Features](screenshots/features.png)

### 🔄 How It Works
![How It Works](screenshots/how-it-works.png)

### 🏠 Dashboard
![Dashboard](screenshots/dashboard.png)

### 📚 AI Study Notes
![Study Notes](screenshots/study-notes.png)

### 💬 Doubt Solver
![Doubt Solver](screenshots/doubt-solver.png)

### 🎯 MCQ Quiz
![Quiz](screenshots/quiz.png)

### 📊 Quiz History
![Quiz History](screenshots/quiz-history.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 📄 **PDF Upload** | Upload a textbook PDF and extract its text |
| 🧠 **AI Summarization** | Get a summary, key points and definitions |
| ❓ **MCQ Quiz Generator** | Auto-generate multiple choice questions for self-assessment |
| 🤖 **Doubt Solver** | Ask questions and get answers based on your uploaded document |
| 📊 **Quiz History** | Review your past quiz scores |
| 🔐 **Authentication** | Register and log in with bcrypt-hashed passwords and Flask sessions |

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask
- **AI Engine:** Groq API (`openai/gpt-oss-120b`)
- **PDF Parsing:** PyPDF2
- **Database:** MySQL-compatible TiDB Cloud
- **Frontend:** HTML, CSS, JavaScript
- **Auth:** bcrypt, Flask sessions
- **Deployment:** Render

---

## 🚀 Getting Started (Run Locally)

### 1. Clone the repository
```bash
git clone https://github.com/Amruta-Dabholkar/EduGenie.git
cd EduGenie
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the root directory:
```env
GROQ_API_KEY=your_groq_api_key_here

DB_HOST=your_mysql_host
DB_PORT=your_port
DB_NAME=your_db_name
DB_USER=your_username
DB_PASSWORD=your_password
DB_SSL=false
# For a hosted database that needs SSL, set DB_SSL=true.
# On Windows, also set DB_SSL_CA to the path of your CA certificate.

SECRET_KEY=your_flask_secret_key
FLASK_ENV=development
```

> Create a Groq API key at [console.groq.com](https://console.groq.com)

### 4. Set up the database

Create an empty database with the name you used for `DB_NAME`. The app creates its tables on startup.

### 5. Run the app
```bash
python app.py
```

Visit `http://localhost:5000` in your browser.

---

## 📁 Project Structure

```
EduGenie/
├── engine/
│   ├── ai_bot.py        # Groq API integration (notes, MCQ, doubt solver)
│   ├── db.py            # Database connection and queries
│   ├── pdf_parser.py    # PDF text extraction
│   └── __init__.py
├── static/
│   ├── css/             # Stylesheets
│   └── js/              # Frontend scripts
├── templates/           # HTML templates (Jinja2)
├── screenshots/         # App screenshots for README
├── uploads/             # Temporary PDF storage (gitignored)
├── app.py               # Main Flask application
├── schema.sql           # Database schema
├── requirements.txt     # Python dependencies
└── .env                 # Environment variables (gitignored)
```

---

## 🔒 Security

- API keys and database credentials are read from environment variables
- Passwords are hashed using `bcrypt`
- User sessions are managed with Flask

---

## ⚠️ Limitations

- Notes, quizzes and document-based answers use only the first 5,000 characters of a PDF
- AI-generated content can contain mistakes, so check important answers against your textbook

---

## 👩‍💻 About the Developer

**Amruta Anand Dabholkar**
B.E. Computer Engineering — YBIT, Sawantwadi (CGPA 8.50)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/amruta-dabholkar)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/Amruta-Dabholkar)

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this useful, please star the repo!
