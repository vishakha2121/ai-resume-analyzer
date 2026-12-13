# AI Resume Analyzer & Job Matcher
### An AI-Powered Resume Intelligence and Job Matching Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/Google-Gemini%20AI-8E75B2?logo=google" />
  <img src="https://img.shields.io/badge/Database-SQLite%20%7C%20PostgreSQL-blue" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

---

## Overview

AI Resume Analyzer & Job Matcher is a Generative AI-powered application designed to help job seekers understand how well their resumes align with specific job descriptions.

The platform uses Google's Gemini API to analyze resume content, extract professional information, identify relevant skills, evaluate job compatibility, and generate actionable recommendations for improving resumes.

Instead of manually comparing resumes against job requirements, users can upload their resumes, provide a job description, and receive an AI-generated evaluation within seconds.

The application combines Generative AI, Natural Language Processing, document processing, intelligent matching, and full-stack development to deliver a practical recruitment intelligence solution.

## Problem Statement

Job seekers frequently struggle to understand whether their resumes meet the requirements of a particular job.

Common challenges include:

- Identifying missing technical and professional skills.
- Understanding job description requirements.
- Measuring resume relevance against a target position.
- Improving resume content and structure.
- Tracking previous resume evaluations.
- Identifying opportunities for professional development.

Traditional resume screening tools often provide basic keyword matching without understanding the contextual relationship between candidate experience and job requirements.

This project addresses these challenges through an AI-powered resume intelligence system.

## Objectives

- Build an intelligent resume analysis platform using Generative AI.
- Extract structured information from PDF resumes.
- Understand job descriptions and required qualifications.
- Evaluate candidate-job compatibility.
- Identify matched and missing skills.
- Generate personalized resume improvement recommendations.
- Maintain analysis history using a relational database.
- Develop a responsive and interactive full-stack application.

## Key Features

### 1. Resume Upload and Parsing

- Upload resumes in PDF format.
- Extract text from uploaded documents.
- Validate file types and file sizes.
- Process extracted resume content.
- Store resume information in the database.

### 2. AI-Powered Resume Analysis

Using Google's Gemini API, the system analyzes:

- Candidate information.
- Technical skills.
- Professional experience.
- Educational qualifications.
- Projects and certifications.
- Professional achievements.

The extracted information is organized into structured JSON responses.

### 3. Job Description Analysis

Users can paste a job description to identify:

- Required technical skills.
- Preferred qualifications.
- Experience requirements.
- Educational requirements.
- Responsibilities.
- Relevant keywords.

### 4. Intelligent Job Matching

The platform compares the candidate's resume with the provided job description.

It generates:

- Overall compatibility score.
- Matched skills.
- Missing skills.
- Partially matched skills.
- Experience alignment.
- Qualification alignment.
- Job-specific recommendations.

**Important:** The match score is an AI-assisted compatibility estimate, not a validated hiring probability or guarantee of selection.

### 5. Resume Improvement Suggestions

The application generates actionable recommendations, including:

- Missing keywords.
- Technical skills to improve.
- Suggestions for improving project descriptions.
- Professional summary improvements.
- Experience section recommendations.
- Formatting and content improvement suggestions.

### 6. Analysis History

- Save previous resume analyses.
- View historical match scores.
- Review previous recommendations.
- Retrieve individual analysis reports.
- Delete previous analysis records.

### 7. Modern Dashboard

- Responsive dashboard.
- Resume upload interface.
- Job description input.
- Interactive analysis results.
- Skill visualization.
- Analysis history.
- Dark and light theme support.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Charts | Recharts |
| Icons | Lucide React |
| Backend | Python |
| API Framework | FastAPI |
| AI Model | Google Gemini API |
| Document Processing | PyPDF / pdfplumber |
| Database ORM | SQLAlchemy |
| Database | SQLite |
| Production Database Option | PostgreSQL |
| Authentication | JWT |
| Password Security | Passlib / bcrypt |
| API Communication | Axios |
| Testing | Pytest |
| Version Control | Git and GitHub |

## System Architecture

The application follows a modular full-stack architecture.

```text
                  USER
                   |
                   v
          REACT FRONTEND
                   |
          Resume Upload / JD
                   |
                   v
             FASTAPI BACKEND
                   |
          ---------------------
          |         |         |
          v         v         v
       Resume    Gemini    Database
       Parser     API      (SQLite)
          |         |
          v         v
       Extract   AI Analysis
       Text      and Matching
          |         |
          -----------
               |
               v
        MATCHING ENGINE
               |
       -----------------
       |       |       |
       v       v       v
     Score  Missing  Suggestions
            Skills
               |
               v
        SAVE ANALYSIS
          IN DATABASE
               |
               v
        API RESPONSE
               |
               v
       REACT RESULTS PAGE
```

## Project Structure

```text
ai-resume-analyzer/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── requirements.txt
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── resume.py
│   │   └── analysis.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user_schema.py
│   │   ├── resume_schema.py
│   │   └── analysis_schema.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth_router.py
│   │   ├── resume_router.py
│   │   ├── analyze_router.py
│   │   └── history_router.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   ├── parser_service.py
│   │   ├── resume_service.py
│   │   ├── analysis_service.py
│   │   └── auth_service.py
│   │
│   ├── prompts/
│   │   ├── resume_extract_prompt.py
│   │   ├── job_extract_prompt.py
│   │   ├── match_prompt.py
│   │   └── suggestions_prompt.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── pdf_utils.py
│   │   ├── json_utils.py
│   │   ├── token_utils.py
│   │   └── logger.py
│   │
│   ├── middleware/
│   │   ├── __init__.py
│   │   └── error_handler.py
│   │
│   ├── database/
│   │   └── seed.py
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_auth.py
│       ├── test_resume.py
│       └── test_analyze.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   ├── public/
│   │   └── favicon.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── pages/
│       │   ├── LandingPage.jsx
│       │   ├── LoginPage.jsx
│       │   ├── RegisterPage.jsx
│       │   ├── DashboardPage.jsx
│       │   ├── ResultPage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── upload/
│       │   ├── analyze/
│       │   ├── result/
│       │   └── history/
│       │
│       ├── context/
│       │   ├── AuthContext.jsx
│       │   └── ThemeContext.jsx
│       │
│       ├── hooks/
│       │   ├── useAuth.js
│       │   ├── useAnalyze.js
│       │   ├── useHistory.js
│       │   └── useTheme.js
│       │
│       ├── services/
│       │   ├── api.js
│       │   ├── authApi.js
│       │   ├── resumeApi.js
│       │   └── analyzeApi.js
│       │
│       ├── utils/
│       │   ├── formatDate.js
│       │   ├── validators.js
│       │   └── constants.js
│       │
│       └── assets/
│           └── logo.svg
│
└── docs/
    ├── ARCHITECTURE.md
    ├── API_DOCS.md
    ├── PROMPTS.md
    ├── SCREENSHOTS/
    └── DEMO_VIDEO_LINK.md
```

## Application Workflow

1. User opens the application.
2. User uploads a PDF resume.
3. Backend validates and extracts resume text.
4. Gemini API analyzes the extracted content.
5. User enters the target job description.
6. AI extracts relevant job requirements.
7. Matching engine evaluates the resume against the job description.
8. Application generates a compatibility score.
9. Matched and missing skills are identified.
10. AI generates personalized improvement recommendations.
11. Analysis results are stored in the SQL database.
12. User views the final report through the React dashboard.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate user |
| GET | `/api/auth/me` | Retrieve current user |

### Resume Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/resume/upload` | Upload resume |
| GET | `/api/resume/list` | List uploaded resumes |
| GET | `/api/resume/{id}` | Retrieve resume details |

### Resume Analysis

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/analyze` | Analyze resume against job description |

### Analysis History

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/history` | Retrieve analysis history |
| DELETE | `/api/history/{id}` | Delete an analysis |

## Database Design

The application uses a relational database to maintain structured information.

### Users Table

Stores user account information.

- id
- email
- password_hash
- created_at

### Resumes Table

Stores uploaded resume metadata and extracted content.

- id
- user_id
- filename
- extracted_text
- uploaded_at

### Analyses Table

Stores AI-generated analysis results.

- id
- resume_id
- job_description
- match_score
- matched_skills
- missing_skills
- suggestions
- created_at

Relationships:

- One user can upload multiple resumes.
- One resume can have multiple analyses.
- Each analysis belongs to one resume.

## Generative AI Implementation

Google Gemini API is the primary intelligence layer.

### Resume Information Extraction

The model extracts structured information such as:

- Personal and professional summary.
- Technical skills.
- Work experience.
- Education.
- Certifications.
- Projects.

### Job Requirement Extraction

The model identifies:

- Mandatory skills.
- Preferred skills.
- Experience requirements.
- Educational qualifications.
- Job responsibilities.

### Resume and Job Matching

The matching engine evaluates the relationship between extracted resume information and job requirements.

The evaluation considers:

- Skill relevance.
- Experience alignment.
- Qualification relevance.
- Contextual similarity.

### Recommendation Generation

Gemini generates personalized recommendations based on the identified gaps.

Structured JSON responses and server-side validation are used to maintain consistent outputs.

## Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- Google Gemini API key.

### 1. Clone the Repository

```bash
git clone https://github.com/vishakha2121/ai-resume-analyzer.git
```

```bash
cd ai-resume-analyzer
```

### 2. Backend Setup

Open the backend directory.

```bash
cd backend
```

Create a Python virtual environment.

```bash
python -m venv venv
```

Activate the environment on Windows PowerShell.

```powershell
.\venv\Scripts\Activate.ps1
```

Install backend dependencies.

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=sqlite:///./database/app.db
SECRET_KEY=your_secure_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Get your Gemini API key:

https://aistudio.google.com/apikey

Never upload your actual API key or `.env` file to GitHub.

### 4. Run the Backend

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open another terminal.

```bash
cd frontend
```

Install frontend dependencies.

```bash
npm install
```

Start the development server.

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## User Interface Design

The application follows a modern AI SaaS design system.

Design characteristics:

- Dark navy interface.
- Purple and cyan gradient accents.
- Glassmorphism cards.
- Smooth animations.
- Interactive charts.
- Responsive layouts.
- Modern typography.
- Accessible interface components.

Planned application screens:

1. Landing Page
2. Login Page
3. Registration Page
4. Dashboard
5. Resume Upload
6. Analysis Results
7. Analysis History

## Security and Reliability

The application is designed with the following security practices:

- Environment-based API key management.
- Password hashing.
- JWT-based authentication.
- Input validation.
- PDF file validation.
- File size restrictions.
- CORS configuration.
- API exception handling.
- Database relationship management.
- Safe JSON parsing and validation.
- Protection against unauthorized resource access.

Uploaded resumes contain personal information. Access controls and secure file handling are important requirements for production deployment.

## Testing

The backend testing strategy uses Pytest.

Planned test coverage:

- Authentication functionality.
- Resume upload validation.
- PDF text extraction.
- Gemini response validation.
- Job matching logic.
- Analysis history.
- API error handling.

Run tests:

```bash
pytest
```

## Deployment

Potential deployment architecture:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | PostgreSQL |
| AI Service | Google Gemini API |
| Source Code | GitHub |

Deployment requires configuring production environment variables, database migrations, CORS, and secure file storage.

## Future Enhancements

The platform can be extended with additional AI capabilities:

1. **RAG-Based Resume Intelligence:** Retrieve relevant resume sections and job requirements using vector search.
2. **Multiple Resume Comparison:** Compare different resume versions against the same job.
3. **AI Cover Letter Generator:** Generate customized cover letters.
4. **Interview Preparation:** Generate technical and behavioral interview questions based on the job description.
5. **LinkedIn Profile Analyzer:** Evaluate professional profiles against job requirements.
6. **Semantic Skill Matching:** Use embedding-based similarity for contextual skill comparisons.
7. **Resume Version Management:** Track improvements across resume versions.
8. **Multi-Job Matching:** Evaluate one resume against multiple job descriptions.
9. **Advanced Analytics:** Track skill gaps and improvement trends.

## Learning Outcomes

This project demonstrates practical experience in:

- Generative AI application development.
- Gemini API integration.
- Prompt engineering.
- Structured LLM outputs.
- Natural Language Processing.
- PDF document processing.
- Intelligent job matching.
- REST API development.
- React application development.
- SQL database design.
- Authentication and authorization.
- Full-stack application architecture.
- AI response validation and error handling.

## Project Status

**Development Status:** Initial project setup.

The project is being developed incrementally, starting with the backend foundation, followed by AI integration, database implementation, frontend development, and testing.

Features described in this README represent the intended project scope and should be marked complete only after implementation and testing.

## Author

**Vishakha Katmore**

Generative AI / Machine Learning Engineer

GitHub: https://github.com/vishakha2121

LinkedIn: https://www.linkedin.com/in/vishakha-katmore-402780278/

## License

This project is licensed under the MIT License.

See the `LICENSE` file for details.

---

<p align="center">
  Built to explore the practical applications of Generative AI in career intelligence and recruitment technology.
</p>

<p align="center">
  <b>AI Resume Analyzer & Job Matcher</b>
</p>