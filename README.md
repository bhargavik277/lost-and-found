# CampusFind - Smart College Lost & Found Management System

Lost. Found. Reconnected.

CampusFind is a full-stack web application for college lost-and-found work. It supports item reporting, rule-based matching, claim review, OTP-based collection verification, notifications, and item status tracking. An administrator makes the final claim decision.

## Overview

CampusFind gives students, administrators, and the Main Security Desk one shared system.

- A student reports a lost item or a found item.
- The system compares new reports with active reports of the opposite type.
- The matching engine calculates a score and stores a score breakdown.
- A student can submit a claim with ownership details.
- An administrator reviews the claim and approves or rejects it.
- An approved claim creates a 6-digit collection OTP.
- The claimant can view the OTP on the Claims page.
- The Main Security Desk verifies the OTP during handover.
- After successful verification, the item is marked as returned.

## Problem

Colleges often handle lost items through messages, notice boards, or word of mouth. This makes it hard to find reports, match items, track claim status, verify ownership, and record handover.

## Features

### Student
- Register and log in.
- Report lost and found items.
- Add item details such as name, category, location, date, and description.
- Upload an item image when needed.
- View personal reports and possible matches.
- Submit a claim with proof details.
- View claim status and notifications.
- View or regenerate a collection OTP after claim approval.

### Administrator
- Log in as an administrator.
- View and manage reports.
- Review matches and score details.
- Review claim details and ownership evidence.
- Approve or reject claims.
- Delete invalid or duplicate reports when needed.
- View analytics and system activity.

### Security Desk
- Log in with the Security role.
- View pending and completed collection records.
- Verify a claimant's collection OTP.
- Complete item handover.
- View collection history.

## Workflow

1. A student reports a lost or found item.
2. The system compares the report with opposite-type active reports.
3. The system stores valid matches with a score and score breakdown.
4. A student submits a claim for a found item.
5. An administrator reviews the claim.
6. If approved, the system creates a collection OTP and collection instructions.
7. The claimant gets the OTP in the app (Claims page and notification).
8. The Security Desk gets a collection notification. The notification does not include the OTP value.
9. Security staff verify the OTP at the desk.
10. After successful verification, the item status becomes `RETURNED`.

## Claim and OTP Security

CampusFind does not approve a claim only because the match score is high. An administrator reviews the claim first.

OTP behavior in the current code:
- The system creates a 6-digit OTP when an admin approves a claim.
- The current code stores both a SHA-256 hash and a plaintext OTP field (`otp_plain`) so the claimant can retrieve the code.
- The OTP expires 72 hours after it is created or regenerated.
- The claimant can view the current OTP through the claim OTP endpoint/page.
- The claimant or an administrator can regenerate the OTP for an approved claim that is not yet collected.
- Security Desk staff verify the OTP during handover.
- The backend checks claim status, OTP presence, expiration, used status, and item status before it completes handover.
- After a correct verification, the claim OTP is marked as used and the item is marked as returned.

## Matching Engine

The matching engine is a rule-based weighted scorer. It is not a machine-learning prediction model.

Weights:
- Item/name similarity: 30%
- Category: 20%
- Location: 20%
- Description: 20%
- Date proximity: 10%

The code also applies hard checks:
- Chronology check: a found item cannot match a lost report when the found date is before the lost date.
- Item-type check: clearly incompatible item types are rejected.

Match labels in the code:
- Strong Match: 80-100
- Possible Match: 60-79
- Weak Match: 40-59
- Low Match: below 40

The default score threshold for storing a match is 40.

## Technology Stack

### Frontend
- React 18
- Vite 5
- Tailwind CSS 3
- React Router DOM 6
- Axios
- Recharts
- lucide-react

### Backend
- Python
- FastAPI
- SQLAlchemy 2
- Pydantic 2 and pydantic-settings
- python-jose (JWT)
- pwdlib with Argon2
- Uvicorn
- Pillow
- python-multipart

### Database
- SQLite for local development (default)
- PostgreSQL support through `DATABASE_URL`

### Testing
- pytest
- pytest-asyncio
- Playwright test file exists for browser flow checks (`tests/e2e_browser_test.py`)

## Project Structure

```text
lost-and-found/
├── README.md
├── campusfind/
│   ├── backend/
│   │   ├── app/
│   │   │   ├── matching/
│   │   │   ├── models/
│   │   │   ├── routes/
│   │   │   ├── schemas/
│   │   │   ├── services/
│   │   │   ├── utils/
│   │   │   └── main.py
│   │   ├── tests/
│   │   ├── requirements.txt
│   │   ├── .env.example
│   │   └── seed.py
│   └── frontend/
│       ├── src/
│       │   ├── components/
│       │   ├── pages/
│       │   ├── services/
│       │   ├── store/
│       │   └── utils/
│       ├── package.json
│       └── vite.config.js
├── data/
└── uploads/
```

## Local Setup

### Prerequisites
- Python with pip
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/bhargavik277/lost-and-found.git
cd lost-and-found
```

### 2. Backend setup

```bash
cd campusfind/backend
python -m venv .venv
```

Activate the virtual environment:

Windows (PowerShell):
```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install dependencies and create the environment file:

```bash
pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell, you can also copy the file with:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set `JWT_SECRET` to a strong value.

Start the backend:

```bash
uvicorn app.main:app --reload
```

Backend URL: `http://127.0.0.1:8000`

### 3. Frontend setup

Open another terminal:

```bash
cd campusfind/frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

The Vite development server proxies API routes to `http://localhost:8000`. If you need a different backend URL, set `VITE_API_URL` in a frontend environment file (for example, `campusfind/frontend/.env.local`).

## Environment Variables

### Backend (`campusfind/backend/.env`)

| Variable | Purpose | Example / default |
|---|---|---|
| `DATABASE_URL` | Database connection string. | Default in code: `sqlite:///./campusfind.db` |
| `JWT_SECRET` | Secret key used to sign JWT tokens. | Set a strong value in `.env` |
| `JWT_ALGORITHM` | JWT signing algorithm. | `HS256` |
| `JWT_EXPIRE_DAYS` | Token lifetime in days. | `30` |
| `CORS_ORIGINS` | Comma-separated allowed frontend origins. | `http://localhost:5173,http://localhost:3000` |
| `UPLOAD_DIR` | Folder for uploaded files. | `uploads` |
| `MAX_FILE_SIZE_MB` | Maximum upload size in MB. | `5` |

Do not commit `.env` files or secrets.

### Frontend

| Variable | Purpose | Example |
|---|---|---|
| `VITE_API_URL` | Backend base URL used by Axios. | `http://127.0.0.1:8000` |

## Database Initialization

On backend startup, the app runs database initialization code:
- It creates missing tables.
- It runs startup migration checks used by the project.
- It ensures demo users exist (admin, student, security).
- It can seed item data from the CSV dataset when the items table is empty and the seed files are available.

## Demo Accounts

The startup code creates or verifies these demo accounts:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@campusfind.edu` | `admin123` |
| Student | `stu001@campus.edu` | `STU001` |
| Security | `security@campusfind.edu` | `security123` |

These credentials are for local demo and testing. Change them before any real use.

## API Documentation

When the backend is running, FastAPI provides:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- Health check: `http://127.0.0.1:8000/health`

## Testing

Run backend tests without the browser flow test:

```bash
cd campusfind/backend
pytest --ignore=tests/e2e_browser_test.py
```

The `tests/` folder includes tests for matching, claims, admin actions, security desk flow, database initialization, and related workflows. The `e2e_browser_test.py` file is a browser-flow test. It needs Playwright plus running frontend and backend servers.

Build the frontend:

```bash
cd campusfind/frontend
npm run build
```

## Screenshots

Screenshots are not included in this repository yet. Add real application screenshots later and place them in a `docs/screenshots/` folder before linking them from this README.

## Limitations

- This project is a college project implementation.
- The matching engine uses rules and text similarity, not machine learning.
- Notification delivery is in-app.
- The repository does not include a production deployment guide in this README.

## License

No `LICENSE` file or explicit license declaration was found in this repository. The owner should choose and add a license before publishing or sharing the project.
