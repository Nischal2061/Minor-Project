# Minor-Project
# Crime Case Analytics and Suspect Risk Prediction System

A web-based investigation support application for organizing crime cases and suspect records, retrieving similar historical cases, reviewing suspect risk indicators, and searching enrolled suspect records using facial biometrics.

> **Important:** This is an academic/project decision-support prototype. Risk scores and biometric similarity results are not proof of guilt or identity. They must be independently verified by qualified investigators and must never be used as the sole basis for arrest, charging, or other consequential decisions.

## Main capabilities

- **Authentication and roles:** JWT-based login for administrator and police-officer accounts.
- **Crime case management:** Register, view, update, delete, and bulk-import crime cases.
- **Suspect registry:** Create and manage suspect profiles and case-linked suspect records.
- **Suspect risk assessment:** Generate a model-based risk score with a tier and contributing-factor explanations.
- **Similar-case retrieval:** Find historical cases with similar case details.
- **Biometric face search:** Extract facial features, enroll suspect face embeddings, and search enrolled records for possible matches.
- **Investigation workspace:** Run combined investigation analysis and review generated results.
- **Analytics and audit history:** View dashboard statistics and recorded user/system activity.
- **GIS map and dossier UI:** Frontend components include case mapping and investigation dossier export interfaces.

Features depend on the data available and the active database/model configuration.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite 6, JavaScript, CSS |
| Maps and icons | Leaflet, lucide-react |
| Backend API | Python, FastAPI, Uvicorn, Pydantic |
| Database access | SQLAlchemy |
| Database | MySQL via PyMySQL; SQLite fallback |
| Risk prediction | pandas, NumPy, scikit-learn, joblib |
| Similar-case retrieval | Python similarity model |
| Face biometrics | ONNX Runtime, YuNet face detection, SFace recognition |
| Authentication | JWT |

## Project structure

The main application source is in `complete proj/`:

```text
complete proj/
├── backend/
│   ├── app/
│   │   ├── api/                 # Authentication, cases, suspects, biometrics,
│   │   │                        # investigation, and analytics endpoints
│   │   ├── core/                # Configuration, database, and security
│   │   ├── models/              # SQLAlchemy schema and biometric ONNX models
│   │   ├── services/            # Face recognition, risk scoring, similarity, seeding
│   │   └── main.py              # FastAPI application entry point
│   ├── models_storage/          # Saved risk model
│   ├── requirements.txt
│   └── .env.example             # Example environment configuration
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── context/             # Authentication context
│   │   ├── pages/               # Cases, suspects, biometrics, history, admin, etc.
│   │   ├── services/api.js      # Backend API client
│   │   └── App.jsx
│   └── package.json
├── similar cases/               # Similar-case model and sample data
└── suspect predict/             # Suspect risk model and training data
```

The supplied archive contains more than one copy/snapshot of the application (including `complete proj/` and `complete proj 5/complete proj/`), plus presentation/report files. The commands below use `complete proj/` as the primary project directory. If you are working from the other snapshot, use its corresponding `complete proj/` directory instead.

## Requirements

- Python 3.10 or newer (use a version supported by the installed scientific/ONNX packages).
- Node.js 20 or newer and npm.
- MySQL Server (recommended) or SQLite fallback.
- Git is optional.

The checked-in backend `requirements.txt` does not list every library imported by the biometric service. Install the additional runtime packages shown below if they are not already installed.

## 1. Backend setup

Open a terminal in the backend directory:

```bash
cd "complete proj/backend"
```

Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the listed dependencies and the additional packages used by face recognition/configuration:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install python-dotenv onnxruntime opencv-python pillow scipy
```

If ONNX Runtime is not available for your operating system/Python version, the biometric service may not load its YuNet/SFace models and face matching may not work as intended.

### Configure the database and secret key

1. Copy `.env.example` to `.env` in the `backend/` directory.
2. Edit `.env` and enter your local MySQL connection details.
3. Replace `SECRET_KEY` with a long, random, private value.

Example configuration:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=police_investigation_db

SECRET_KEY=replace_with_a_long_random_secret
ACCESS_TOKEN_EXPIRE_MINUTES=1440
```

Start MySQL before starting the API if you want to use MySQL. The application attempts to create the configured database and connect to it. If MySQL connection fails, the backend falls back to the SQLite database file at `backend/police_investigation.db`.

**Security:** Never commit or share your real `.env`, database passwords, JWT secrets, private keys, or real personal/biometric data. The uploaded archive includes environment/credential-related files; review and remove sensitive files and rotate any credentials before sharing or deploying the project.

### Start the backend

Run from `complete proj/backend/`:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

API base URL:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

Health endpoint:

```text
http://127.0.0.1:8000/api/health
```

At startup, the application creates database tables and attempts to seed demonstration users and sample historical cases.

## 2. Frontend setup

Open a second terminal:

```bash
cd "complete proj/frontend"
npm install
npm run dev
```

Vite prints the local development URL (normally `http://localhost:5173`). Open that URL in your browser.

The API client currently uses:

```text
http://localhost:8000/api
```

If your backend runs on a different host or port, update `API_BASE` in `frontend/src/services/api.js` to match.

### Build the frontend

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Demo login accounts

The backend seeder defines these demonstration accounts:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@police.gov` | `Admin@123` |
| Police officer | `officer@police.gov` | `Officer@123` |
| Police officer | `officer.john@police.gov` | `Officer@123` |

These are public demo credentials embedded in the source code. Change or disable them before any deployment, and do not use them in a real environment.

## API overview

The API is mounted under `/api`. Main route groups include:

| Route group | Purpose |
|---|---|
| `/api/auth` | Login, current user, and user administration |
| `/api/cases` | Crime case management, imports, similar cases |
| `/api/suspects` | Suspect registry and risk-related operations |
| `/api/biometrics` | Face extraction, enrollment, search, biometric statistics |
| `/api/investigation` | Investigation analysis and history |
| `/api/analytics` | Dashboard analytics and audit logs |

Use `/docs` for the exact request/response schemas exposed by the running backend.

## Machine-learning and biometric assets

- The risk prediction model is stored as a `.joblib` file and is loaded by the suspect-risk service. The service may train a model from the configured CSV file if the expected model file is missing.
- Similar-case retrieval uses the Python implementation and sample case data under `similar cases/`.
- Face recognition loads the YuNet and SFace ONNX model files under `backend/app/models/biometrics/`.
- Face matching quality depends on enrollment image quality, lighting, pose, camera quality, model compatibility, and threshold configuration. A similarity score is not a verified identity.

Do not describe model outputs as guaranteed accurate. Evaluate the models on representative, consented, properly labelled data and document false-positive and false-negative rates before any operational use.

## Troubleshooting

**Backend cannot connect to MySQL**
- Confirm the MySQL service is running.
- Check host, port, username, password, and database name in `backend/.env`.
- Check the backend log to see whether SQLite fallback was activated.

**Frontend cannot reach the API**
- Confirm the backend is running on port `8000`.
- Confirm `API_BASE` in `frontend/src/services/api.js` matches the backend URL.
- Check browser developer tools and backend CORS/network logs.

**Biometric model files do not load**
- Confirm the ONNX files exist in `backend/app/models/biometrics/`.
- Install a compatible `onnxruntime` build and the additional image-processing dependencies.
- Check backend startup logs for model-loading errors.

**No sample cases appear**
- Confirm the `similar cases/sample_data.csv` file exists at the path expected by the backend.
- Review backend startup logs for seeding or database errors.

## Responsible use and privacy

This project handles sensitive case records and biometric data. Use only data you are authorized to process and ensure appropriate consent, access controls, retention, and security safeguards. Restrict access to authorized users, protect database backups, and avoid exposing real suspect photos, face embeddings, or case details in public repositories or presentations.

The system is an academic prototype and is not a substitute for professional investigation, forensic examination, legal process, or human review.

## License

No license file was identified in the supplied project archive. All rights and reuse permissions should be clarified by the project owner before redistribution.
