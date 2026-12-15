# Simple Q&A Backend

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

A lightweight Question and Answer backend service implemented with both **FastAPI** and **Flask** entrypoints. Either framework can be run independently to accept validated 12-question submissions, store them in a shared **SQLite** database via **SQLAlchemy**, and retrieve stored answers using a token-protected endpoint.

## Features

- **Dual Framework Support**: Run either the **FastAPI** (`main_fastapi.py`) or **Flask** (`main_flask.py`) server independently against the same database and models.
- **Validated 12-Question Submissions**: Accepts a list of 12 `{ id, answer }` items, sorts them by `id`, validates field types with **Pydantic** (`AnswersResponse`), and persists them to SQLite.
- **Token-Protected Retrieval**: Secures answer listing behind a query-parameter token check.
- **CORS Middleware (FastAPI)**: Preconfigured `CORSMiddleware` for local development origins.
- **Standardized JSON Envelope**: Returns a consistent `{ status, message, result }` response structure powered by `ResponseCode` and `ResponseMessage` enums.
- **CSV Export Companion**: Database records can be exported to CSV using [SqlToCsv](https://github.com/arbabpouri/SqlToCsv).

## Tech Stack

- **Language**: Python 3.11+ (`enum.StrEnum`)
- **Web Frameworks**: FastAPI (+ Uvicorn), Flask
- **Data Validation**: Pydantic
- **Database & ORM**: SQLite, SQLAlchemy

## Project Structure

```text
simple-qna-backend/
├── main_fastapi.py       # FastAPI app (/get-answer, /show-answer)
├── main_flask.py         # Flask app (/answers)
├── database.db           # SQLite database file
├── modules/
│   ├── database.py       # SQLAlchemy engine, session, and QuestsAndAnswers model
│   ├── enums.py          # ResponseCode (IntEnum) and ResponseMessage (StrEnum)
│   └── response.py       # Pydantic Response envelope model
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11 or higher
- `pip`

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Arbabpouri/simple-qna-backend.git
   cd simple-qna-backend
   ```

2. Create and activate a virtual environment (optional, recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install fastapi uvicorn flask pydantic sqlalchemy
   ```

4. (Optional) Initialize the SQLite tables if `database.db` is missing or recreated:

   ```bash
   python modules/database.py
   ```

## Configuration

Configuration values are defined directly in the source files (no `.env` file is used):

| Setting | Location | Default Value | Description |
| --- | --- | --- | --- |
| `ــTOKEN__` | `main_fastapi.py`, `main_flask.py` | `5f5c92f0-3a37-41c6-b96d` | Access token required to query stored answers |
| Database URI | `modules/database.py` | `sqlite:///database.db` | SQLAlchemy SQLite connection string |
| `origins` | `main_fastapi.py` | `localhost`, `localhost:8080`, `localhost.tiangolo.com` | Allowed CORS origins for the FastAPI app |

## Usage

### Run the FastAPI Server

```bash
python main_fastapi.py
```

The server starts on `http://127.0.0.1:5000`.

- **`POST /get-answer`** — Submit a list of 12 answers.
- **`GET /show-answer?token=<TOKEN>`** — Retrieve all stored answers.

### Run the Flask Server

```bash
python main_flask.py
```

The server starts on `http://127.0.0.1:5000`.

- **`POST /answers`** — Submit a list of 12 answers.
- **`GET /answers?token=<TOKEN>`** — Retrieve all stored answers.

### Request & Response Format

#### Submit Answers (`POST`)

The payload must contain exactly 12 items. When sorted by `id`, items 1, 4, 5, 8, and 12 are validated as strings, and items 2, 3, 6, 7, 9, 10, and 11 are validated as integers:

```json
{
  "answers": [
    { "id": 1, "answer": "Answer 1" },
    { "id": 2, "answer": 5 },
    { "id": 3, "answer": 3 },
    { "id": 4, "answer": "Answer 4" },
    { "id": 5, "answer": "Answer 5" },
    { "id": 6, "answer": 10 },
    { "id": 7, "answer": 2 },
    { "id": 8, "answer": "Answer 8" },
    { "id": 9, "answer": 1 },
    { "id": 10, "answer": 4 },
    { "id": 11, "answer": 7 },
    { "id": 12, "answer": "Answer 12" }
  ]
}
```

#### Response Codes (`modules/enums.py`)

| Status Code | Message | Meaning |
| --- | --- | --- |
| `0` | `ok` | Request succeeded |
| `1` | `Error in process` | Unexpected server/database error |
| `2` | `invalied data` | Missing/invalid payload, wrong answer count, or missing token |
| `3` | `Token is invalied` | Provided token does not match `ــTOKEN__` |
