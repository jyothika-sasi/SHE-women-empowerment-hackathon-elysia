<div align="center">

# SHE 🌸
### Spark Her Empowerment

*A digital platform empowering women through personalized skill development, mentorship, and career opportunities.*

[![Live Demo](https://img.shields.io/badge/demo-live-ec4899?style=for-the-badge)](https://she-women-empowerment-hackathon-elysia.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Made at TinkerHub](https://img.shields.io/badge/Made%20at-TinkerHub-red?style=for-the-badge)](https://tinkerhub.org)

**🔗 [Live Project](https://she-women-empowerment-hackathon-elysia.onrender.com)**

</div>

---

## Basic Details

### Team Name: **Elysia**

### Team Members
- **Member 1:** Jyothika Sasi — College of Engineering, Chengannur
- **Member 2:** Nilofar Fathima — College of Engineering, Chengannur

### Hosted Project Link
🔗 [https://she-women-empowerment-hackathon-elysia.onrender.com](https://she-women-empowerment-hackathon-elysia.onrender.com)

---

## Project Description

**SHE (Spark Her Empowerment)** is a comprehensive digital platform dedicated to empowering women through skill development, mentorship, and career opportunities. The platform provides personalized learning paths, connects women with expert mentors, and facilitates job placements through an integrated ecosystem of courses, assessments, and recruiter connections.

## The Problem Statement

Women, especially from underserved communities, face significant barriers in accessing quality education, professional mentorship, and job opportunities. Traditional learning platforms lack personalized guidance, while mentorship programs are often expensive and inaccessible. Additionally, women re-entering the workforce after career breaks struggle to find opportunities that match their updated skill sets.

## The Solution

SHE addresses these challenges through:

- **Personalized Skill Assessment** — Tests that evaluate current skills and recommend customized learning paths
- **Diverse Course Catalog** — Free courses in high-demand fields (tech, business, and creative arts like baking, stitching, and beauty)
- **Expert Mentorship** — Direct connection with industry professionals for guidance and support
- **Job Matching** — Job recommendations and a built-in application flow based on completed courses and skills

---

## Technical Details

### Technologies/Components Used

**For Software:**

| Category | Used |
|---|---|
| **Languages** | Python, HTML, CSS, JavaScript |
| **Frameworks** | Flask, Jinja2, SQLAlchemy, Flask-Login |
| **Libraries** | Flask-SQLAlchemy, Flask-Bcrypt, Flask-SocketIO, Werkzeug, datetime, os, re |
| **Database** | SQLite |
| **Server** | Gunicorn (production) |
| **Tools** | VS Code, Git, GitHub |
| **Hosting** | Render |

**System Requirements:**
- Python 3.8 or higher
- Minimum 4GB RAM
- 500MB free disk space
- Internet connection (for Google Fonts & live features)
- Any modern web browser (Chrome / Firefox / Edge)

---

## Features

### 👩 For Women Learners
- **Skill Assessment** — A short quiz on signup that checks education, interests, and computer skills to personalize your learning path
- **Explore Courses** — Browse 16+ courses made for women across categories like Bakery, Stitching, Coding, Fashion, and Beauty, filterable by category or level
- **My Courses** — Personal learning dashboard showing mentor-led courses separately at the top, with progress bars for every enrolled course
- **Mentor Selection** — Browse verified mentors, view their expertise, and send mentorship requests in one click
- **Mentor Chat** — Chat directly with your mentor inside each course, with context-aware greetings based on the course
- **Job Board** — View and apply to job listings posted by recruiters, directly within the platform
- **Certificates** — Automatically issued upon 100% course completion

### 👩‍🏫 For Mentors
- **Mentor Dashboard** — View active mentees and pending requests at a glance
- **Request Management** — Accept or decline mentorship requests with one click
- **Teaching Profile** — Name and subjects displayed to students so they always know who's guiding them

### 🧑‍💼 For Recruiters
- **Post Jobs** — Create listings with title, description, location, requirements, and salary range
- **View Applicants** — See everyone who applied along with their details
- **Application Status** — Mark applicants as shortlisted, rejected, or hired

### 🔐 Security
- Passwords are hashed with Flask-Bcrypt and never stored as plain text
- Role-based access control on every page
- Secure session management via Flask-Login

---

## Implementation

### Installation

```bash
# Clone the repository
git clone https://github.com/jyothika-sasi/SHE-women-empowerment-hackathon-elysia.git
cd SHE-women-empowerment-hackathon-elysia

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run

```bash
python app.py
```

The app will be available at `http://localhost:5000`.

### Deploying on Render

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn app:app`

---

## Project Documentation

### Screenshots

**Landing Page** — Hero section introducing SHE's mission, with live impact stats (5,284+ women enrolled, 93% job placement rate, 4.9★ average rating, always free).

**Dashboard** — Personalized welcome screen with quick access to Skill Assessment, Book a Mentor, and Browse Jobs, plus recommended courses and available mentors.

**Explore Courses** — Filterable course catalog covering categories like Bakery Management, Stitching & Tailoring, Web Development, Fashion Design, and Hair Dressing & Styling.

**Success Stories** — Real testimonials from women who found jobs and built businesses through the platform.

**Signup Flow** — Role-based account creation, letting users join as a Woman, Mentor, or Recruiter.

*(Add screenshot image files to a `docs/` or `assets/` folder in the repo and reference them here, e.g. `![Dashboard](docs/dashboard.png)`)*

### System Architecture

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Browser    │ ───▶ │  Flask App    │ ───▶ │   SQLite    │
│ (HTML/CSS/JS)│ ◀─── │ (Jinja2, ORM) │ ◀─── │  Database   │
└─────────────┘      └──────────────┘      └─────────────┘
                             │
                             ▼
                   Flask-Login (Sessions)
                   Flask-Bcrypt (Password Hashing)
                   Flask-SocketIO (Real-time Chat)
```

**Data flow:** Users interact with the Flask backend through Jinja2-rendered templates. Flask-Login manages authenticated sessions across the three roles (Woman, Mentor, Recruiter), while Flask-SQLAlchemy handles all database reads/writes to SQLite. Mentor-student chat is powered by Flask-SocketIO for real-time messaging.

---

## Team Contributions

- **Jyothika Sasi** — Backend development (Flask, database design, authentication), deployment on Render
- **Nilofar Fathima** — Frontend design & UI/UX, course content curation, testing

---

## AI Tools Used

**Tool Used:** Claude (Anthropic)

**Purpose:**
- Debugging deployment issues on Render (GitHub App permissions, build/start command configuration)
- Guidance on connecting the GitHub repository to Render's Git provider
- README documentation generation

**Human Contributions:**
- Architecture design and planning
- Core Flask application logic (auth, course enrollment, mentorship, job board)
- UI/UX design decisions
- Feature implementation and testing

---

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.

---

<div align="center">

Made with ❤️ at TinkerHub
by Jyothika Sasi & Nilofar Fathima

</div>
