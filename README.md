# Maharshi Udyog – AI Sales Performance Analytics

An AI-powered sales management and analytics application built to help Maharshi Udyog manage customer enquiries, track follow-ups, monitor sales performance, and make data-driven decisions.

## Features

### 1. AI Sales Enquiry Management
- Capture and manage customer enquiries.
- Extract customer information using AI.
- Identify required machines and enquiry categories.
- Automatically assign enquiry priority.
- Generate personalized follow-up email drafts.

### 2. Team Assignment and Lead Management
- Suggest the appropriate team for each enquiry.
- Assign enquiries to salespeople.
- Track lead status and follow-up dates.
- Maintain customer communication history.
- Generate AI-powered next-action suggestions.

### 3. Sales Performance Analytics
- Track total customer enquiries.
- Analyze enquiries by country.
- Analyze enquiries by machine category.
- Monitor pending follow-ups.
- View salesperson allocation.
- Track converted and lost enquiries.
- Calculate average customer response time.
- Identify enquiries without scheduled follow-ups.
- Filter analytics by date range.

## Technology Stack

**Backend**
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL

**AI**
- Groq API
- LLM-based information extraction
- AI-powered enquiry classification and prioritization
- AI-generated sales recommendations

**Frontend**
- HTML
- CSS
- JavaScript

## Project Structure

```text
ai-sales-performance-DB/
│
├── main.py
├── index.html
├── README.md
├── requirements.txt
├── pyproject.toml
├── .gitignore
└── .env
```

## Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_postgresql_connection_string
GROQ_API_KEY=your_groq_api_key
RESEND_API_KEY=your_resend_api_key
SENDER_EMAIL=your_sender_email
SENDER_NAME=Maharshi Udyog Sales Team
COMPANY_PHONE=your_company_phone
```

Never upload your `.env` file or expose your API credentials publicly.

## Run Locally

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd ai-sales-performance-DB
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create `.env` and add your PostgreSQL connection string and Groq API key.

### 6. Start the application

```bash
python -m uvicorn main:app --reload
```

## Application URLs

- Dashboard: `http://127.0.0.1:8000/dashboard`
- API Documentation: `http://127.0.0.1:8000/docs`
- Health Check: `http://127.0.0.1:8000/health`

## Main API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/enquiries` | Create and process enquiries |
| GET | `/enquiries` | Retrieve enquiries |
| GET | `/enquiries/{id}` | Retrieve a specific enquiry |
| PATCH | `/enquiries/{id}/status` | Update enquiry status |
| PATCH | `/enquiries/{id}/assignment` | Assign a team |
| PATCH | `/enquiries/{id}/follow-up` | Schedule follow-ups |
| PATCH | `/enquiries/{id}/lead-status` | Update lead status |
| GET | `/enquiries/{id}/communications` | View communication history |
| POST | `/enquiries/{id}/suggest-next-action` | Generate AI next action |
| GET | `/analytics/sales-performance` | Retrieve sales analytics |
| GET | `/follow-ups` | Retrieve follow-up records |
| GET | `/reports/daily-follow-ups` | Generate daily follow-up report |
| GET | `/reports/follow-up-summary` | Retrieve follow-up summary |

## Sales Analytics Definitions

- **Converted enquiries:** Enquiries with status `Qualified`.
- **Lost enquiries:** Leads with status `Not Interested`.
- **Pending follow-ups:** Active leads with a follow-up date today or earlier.
- **Average response time:** Average time between enquiry creation and the first outgoing communication.
- **Enquiries without follow-up:** Active leads without a scheduled follow-up.

## Repository

GitHub: Add your repository URL here.

---

**Developed for Maharshi Udyog**