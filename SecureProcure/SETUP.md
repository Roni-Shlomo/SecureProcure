# SecureProcure - Setup and run instructions

## Prerequisites

- Python 3.11 or 3.12 recommended (not runtime-verified)
- PostgreSQL running locally on port 5432
- pgAdmin (optional), VS Code and its Live Server extension
- Internet access for the initial Sentence Transformers model download

Create a PostgreSQL database named `CyberSecurityProject` (preserve capitalization).

## 1. Backend (Windows PowerShell)

From the repository root:

```powershell
cd CyberSecurityProject
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"
```

Edit `.env`: set your PostgreSQL password and paste the generated secret into `JWT_SECRET_KEY`. Never commit this file.

```powershell
python generate_certs.py
python -m app.create_tables
python -m uvicorn app.main:app --host localhost --port 8000 --ssl-certfile app/certs/server.crt --ssl-keyfile app/certs/server.key
```

Visit https://localhost:8000/health. The generated HTTPS certificate is self-signed for local development; verify that the address is localhost before accepting the browser warning. Never bypass certificate warnings for public websites.

## 2. Frontend

Open `CyberSecurityProjectFrontend` in VS Code. Right-click `web.html` and select **Open with Live Server**. Use port 5500 (localhost or 127.0.0.1), as configured in backend CORS. Register a test user to explore the application.

## 3. Subsequent runs

From the backend directory:

```powershell
.\.venv\Scripts\Activate.ps1
python -m uvicorn app.main:app --host localhost --port 8000 --ssl-certfile app/certs/server.crt --ssl-keyfile app/certs/server.key
```

Then start Live Server again. Keep PostgreSQL running. If local certificates are missing, run `python generate_certs.py` again.

## Notes

The bundled Isolation Forest artifact records scikit-learn 1.6.1; that version is pinned. Other dependency versions are not fully locked. These instructions were adapted from the original Windows setup guide and have not been end-to-end tested in a live PostgreSQL/browser environment.
