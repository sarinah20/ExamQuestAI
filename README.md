# ExamQuest AI

A Flask and SQLite web application for organizing upcoming exams, tracking subjects, and generating personalized day-by-day study schedules based on remaining days, daily study hours, and preparation level.

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.3-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/Flask--SQLAlchemy-3.1.1-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Jinja2](https://img.shields.io/badge/Templates-Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)

---

## Key Features

- **User Registration & Login (`/register`, `/login`)**: Stores user accounts (`User` model: `username`, `email`, `password`) in SQLite via Flask-SQLAlchemy and validates credentials before redirecting to the dashboard.
- **Exam & Subject Management (`/create_exam`, `/add_subject`)**: Lets users create an exam with a target date (`Exam` model) and attach subjects with unit counts (`Subject` model).
- **Adaptive Study Plan Generator (`/planner_setup`, `/generate_plan`)**:
  - Calculates remaining study days until the exam date and computes total units and average units per day.
  - Distributes units across subjects in round-robin order and adds extra unit priority to the user's least favorite subject.
  - Scales daily unit limits based on daily study hours (`<= 2h`: 1 unit/day, `<= 4h`: 2 units/day, `> 4h`: 3 units/day) and preparation level (`Beginner` or `Revision Only`).
  - Outputs a structured day-by-day schedule with tailored preparation guidance.
- **Exam Dashboard (`/dashboard`)**: Displays the active exam title, exam date, countdown of days remaining, and list of added subjects.

---

## Architecture / How It Works

```text
Browser (HTML Forms / Templates)
        |
        v
[Flask Routes in app.py]
   |-- /register, /login      --> User authentication against SQLite
   |-- /create_exam           --> Saves Exam (name, date)
   |-- /add_subject           --> Saves Subject (name, total_units)
   |-- /dashboard             --> Computes days remaining & lists subjects
   |-- /planner_setup         --> Collects hours, level & subject preferences
   |-- /generate_plan         --> Builds day-by-day round-robin study schedule
        |
        v
[SQLite Database (database.db via Flask-SQLAlchemy)]
   |-- User  (id, username, email, password)
   |-- Exam  (id, exam_name, exam_date, user_id)
   |-- Subject (id, subject_name, total_units, exam_id)
```

---

## Project Structure

```text
ExamQuestAI/
├── app.py                     # Main Flask application, SQLAlchemy models, and all routes
├── requirements.txt           # Python dependencies (Flask, SQLAlchemy, Google Generative AI, etc.)
├── .gitignore                 # Ignores venv/, .env, __pycache__/, and database.db
├── templates/
│   ├── register.html          # User registration form
│   ├── login.html             # User login form
│   ├── exam.html              # Exam creation form
│   ├── subjects.html          # Subject & unit count form
│   ├── planner.html           # Study planner setup form
│   ├── dashboard.html         # Placeholder template for dashboard UI
│   └── quiz.html              # Placeholder template for future quiz UI
└── static/
    ├── css/
    │   └── style.css          # Placeholder stylesheet
    └── js/
        └── script.js          # Placeholder client-side script
```

---

## Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sarinah20/ExamQuestAI.git
cd ExamQuestAI
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

On startup, `db.create_all()` automatically initializes `database.db` in the instance/project directory, and the Flask development server starts at `http://127.0.0.1:5000`.

**Available Routes:**
- `/` : Home welcome endpoint
- `/register` : Create a new user account
- `/login` : Log in with email and password
- `/create_exam` : Add an exam name and target date
- `/add_subject` : Add subjects and unit counts
- `/dashboard` : View exam countdown and subjects
- `/generate_plan` : Generate a day-by-day study plan

---

## Future Roadmap

- **AI Quiz Generation**: Connect `google-generativeai` (already included in `requirements.txt`) to `templates/quiz.html` to generate subject-specific practice questions.
- **Session Management & Password Hashing**: Integrate `Flask-Login` (listed in `requirements.txt`) and `Werkzeug` password hashing for multi-user authentication.
- **Frontend Styling & Dashboard UI**: Populate `templates/dashboard.html`, `static/css/style.css`, and `static/js/script.js` for a unified, styled interface.

---

## Author

**Sarinah Siddiqui**  
B.Sc. IT Graduate | AI Automation & Python Developer  
[LinkedIn](https://www.linkedin.com/in/sarinah-at-tech/)
