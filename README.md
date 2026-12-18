![FreelaTracker — Freelance Proposal Management by AnduxTech](./freelatracker-banner.webp)

<p align="center"><strong>English</strong> · <a href="./README.es.md">Español</a></p>

# FreelaTracker

**Keep freelance opportunities organized, from the first proposal to the final decision.**

FreelaTracker is a personal web dashboard developed under [AnduxTech](https://github.com/AnduxTech) to track proposals submitted through freelance platforms such as Workana and Freelancer. It brings proposal records, their current status and basic performance indicators into one place.

The project addresses a practical problem: managing multiple applications without losing track of clients, offers, follow-ups or outcomes.

## Features

- Account registration and authentication independent of freelance platforms.
- Proposal records with client, platform, project title, publication link, offered amount, currency, status and internal notes.
- Proposal management and a table scoped to the authenticated user, as documented by the project.
- Status tracking: draft, submitted, in negotiation, accepted and rejected.
- Basic metrics: total proposals, accepted, rejected and pending proposals, and closing rate.
- A compact, dark-themed web interface for everyday use.

The project tracks proposal information entered by the user; it does not claim to integrate with marketplace APIs or submit proposals automatically.

## Interface

The [screenshots directory](./docs/screenshots) contains previews of the existing dashboard, including the login screen, proposal form, proposal table and summary metrics. These images may still show the project's previous AnduX Dev branding.

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python · FastAPI |
| Frontend | HTML · CSS |
| Data layer | SQLAlchemy |
| Request and response schemas | Pydantic |
| Development database | SQLite |
| PostgreSQL configuration | Neon |
| Authentication | JWT access tokens and token revocation |
| ASGI server | Uvicorn |

## Project structure

```text
freelatracker/
├── .github/workflows/   # GitHub workflow definitions
├── app/
│   ├── main.py          # FastAPI entry point
│   ├── config.py        # Application configuration
│   ├── database.py      # Database engine and sessions
│   ├── models.py        # ORM models
│   ├── schemas.py       # Pydantic schemas
│   ├── auth.py          # Authentication logic
│   ├── routers/
│   │   ├── auth.py      # Account and authentication routes
│   │   └── proposals.py # Proposal routes and statistics
│   └── static/
│       ├── index.html   # Dashboard interface
│       └── styles.css   # Dashboard styles
├── docs/screenshots/    # Interface previews
├── migrations/          # Database migration files
├── tests/               # Test files
├── .env.example         # Example environment configuration
├── requirements.txt     # Python dependencies
└── test_db.py           # Database test script
```

Core database tables documented in the original project: `users`, `proposals` and `revoked_tokens`.

## Run locally

The following setup follows the project's existing development documentation. Python, pip and Git are required.

### 1. Clone the repository

```bash
git clone https://github.com/AnduX100/freelatracker.git
cd freelatracker
```

### 2. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Set up the environment

Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

Linux or macOS:

```bash
cp .env.example .env
```

Review the configuration in the local `.env` file before running the application. The documented development configuration uses SQLite.

### 5. Start the application

```bash
uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

## PostgreSQL configuration

The repository documents an alternative staging or production database configuration using PostgreSQL on Neon. This is configuration guidance, not a claim that a public deployment is currently available.

1. Create a PostgreSQL database and obtain its connection string.
2. Configure the environment variables locally. Example syntax for PowerShell:

```powershell
$env:FREELATRACKER_ENV = "prod"
$env:FREELATRACKER_SECRET_KEY = "<replace-with-a-long-random-secret>"
$env:FREELATRACKER_DATABASE_URL = "postgresql+psycopg2://USER:PASS@HOST/dbname"
$env:FREELATRACKER_AUTO_CREATE_TABLES = "false"
```

3. Review the database scripts in [migrations](./migrations) and apply the appropriate schema before starting the server with automatic table creation disabled. The documented schema includes `users`, `proposals` and `revoked_tokens`.
4. For local validation of the configuration, run:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Use the connection parameters required by your database provider, including TLS settings. Keep secrets out of version control. Before exposing the application publicly, review authentication, access controls, database configuration and HTTPS deployment.

## Security and project status

- Use a dedicated application password, not your real Workana or Freelancer password.
- Do not commit active credentials, tokens, private environment files or databases containing real user or client data.
- Review tracked SQLite databases and repository history before sharing or deploying the project; use synthetic data for demonstrations.

FreelaTracker is a personal portfolio project in development. The presence of [tests](./tests) and [workflows](./.github/workflows) does not by itself establish that tests are currently passing or that the application has completed a security review. A public demo has not been confirmed.

## Roadmap

Planned improvements from the original project:

- [ ] Date-range and platform filters.
- [ ] CSV and Excel export.
- [ ] Project-category tags.
- [ ] Charts and extended dashboard analytics.
- [ ] English and Spanish interface localization.

These items are planned, not advertised as implemented.

## License

The original documentation identifies the intended license as MIT. A standalone license file should be confirmed before relying on those terms.

## Author

**Jorge Alejandro Marín Gallego** (Alejandro Marín) · Colombia  
Founder of [AnduxTech](https://github.com/AnduxTech).

[GitHub profile](https://github.com/AnduX100) · [AnduxTech](https://github.com/AnduxTech)

<p align="center"><sub>AnduxTech · From Circuits to Code.</sub></p>

GitHub profile · AnduxTech
<p align="center"><sub>AnduxTech · From Circuits to Code.</sub></p>
