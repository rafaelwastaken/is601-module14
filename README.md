# IS601 Module 14

Building onto the previous modules by adding full BREAD functionality for calculations in the FastAPI calculator app

## Project Structure

```text
app/
  crud/         # database operations
  db/           # SQLAlchemy engine/session
  factories/    # calculation factory logic
  models/       # SQLAlchemy models (user, calculation)
  schemas/      # Pydantic schemas
  static/       # login/register/calculations frontend pages and assets
  main.py       # FastAPI routes (health, auth, users, calculations)
tests/
  unit/         # unit tests
  integration/  # API integration tests
  e2e/          # Playwright browser tests
```

## Prerequisites

- Python 3.12+
- Node.js 20+
- Docker (CLI or Desktop) for running the containers locally for testing & stuff

## Local Setup

### Python dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

### Node dependencies (Playwright)

```powershell
npm ci
npx playwright install chromium
```

## Run the API Locally

Default database is SQLite (`app.db`) when `DATABASE_URL` is not set.

```powershell
uvicorn app.main:app --reload
```

Health check: http://127.0.0.1:8000/health

OpenAPI docs:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## Front-End Pages

- Registration page: http://127.0.0.1:8000/register.html
- Login page: http://127.0.0.1:8000/login.html
- Calculations dashboard: http://127.0.0.1:8000/calculations.html

Client-side behavior:

- Email format validation
- Minimum password length validation (8)
- Confirm password validation on register page
- JWT token stored in `localStorage` key `jwt_token` on success
- Calculation input validation (number checks, allowed operation types, divide-by-zero guard)

## API Endpoints

### JWT Auth

- `POST /register` with `email` and `password`
- `POST /login` with `email` and `password`

Successful responses return:

- `access_token`
- `token_type` (`bearer`)

### Existing User Routes

- `POST /users/register`
- `POST /users/login`

### Calculations

- `GET /calculations` browse current user's calculations
- `GET /calculations/{id}` read one calculation by ID (current user only)
- `POST /calculations` add a new calculation
- `PUT /calculations/{id}` edit an existing calculation
- `DELETE /calculations/{id}` delete a calculation

Notes:

- These routes require `Authorization: Bearer <jwt>`
- Access to another user's calculations returns not found

## Running Tests Locally

### Run all Python tests

```powershell
pytest -q
```

### Run Playwright E2E tests

Start the API first (local or Docker), then run:

```powershell
npx playwright test
```

Covered E2E scenarios include:

- Positive: register/login, create/read/update/delete calculations
- Negative: invalid credentials, invalid inputs, unauthorized/missing token, invalid token

## Docker

### Build and run services

```powershell
docker compose up --build
```

### Run detached

```powershell
docker compose up -d
```

### Stop services

```powershell
docker compose down
```

Services:

- `db`: PostgreSQL 16
- `api`: FastAPI app on port `8000`
