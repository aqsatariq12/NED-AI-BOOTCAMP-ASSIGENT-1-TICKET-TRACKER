# Mini Task / Ticket Tracker

A simple ticket management application built with **FastAPI, SQLite, Pydantic, Streamlit, and Pytest**.

## Features

- Create tickets with title, description, and priority.
- View all saved tickets.
- Update ticket status (`open`, `in_progress`, `done`).
- Update ticket priority (`low`, `medium`, `high`) through the API.
- Validate user input using Pydantic.
- Store tickets permanently in SQLite.
- Automated tests using Pytest.

## Project Structure

```text
08_class5_starter_repo/
│
├── app/
│   ├── __init__.py
│   ├── db.py
│   ├── main.py
│   └── schemas.py
│
├── tests/
│   └── test_tickets.py
│
├── ui/
│   └── streamlit_app.py
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation

1. Clone the repository or copy the project folder.
2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

4. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

5. Create a `.env` file by copying `.env.example`.

## Run the FastAPI Backend

```bash
python -m uvicorn app.main:app --reload
```

API URL: http://127.0.0.1:8000

Interactive API documentation: http://127.0.0.1:8000/docs

## Run the Streamlit UI

Open another terminal and activate the virtual environment.

```bash
python -m streamlit run ui/streamlit_app.py
```

UI URL: http://localhost:8501

## Run Tests

```bash
python -m pytest -v
```

The test suite covers:

- API health check.
- Ticket creation and listing.
- Ticket status updates.
- Invalid priority validation.
- 404 response for missing tickets.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API health |
| POST | `/tickets` | Create a ticket |
| GET | `/tickets` | List all tickets |
| PATCH | `/tickets/{ticket_id}` | Update ticket status or priority |

## Technologies Used

- Python
- FastAPI
- SQLite
- Pydantic
- Streamlit
- HTTPX
- Pytest
- Git

## Database

Tickets are stored in an SQLite database. The database is initialized automatically when the API starts.

Test cases use temporary databases through pytest's `tmp_path` fixture.

## Author

Mini Ticket Tracker – NED AI Bootcamp, Week 1, Day 2.