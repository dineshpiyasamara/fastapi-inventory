# Simple FastAPI Inventory Project

This beginner project keeps `main.py` and the frontend in the root while placing the required backend scripts inside a small `app` package:

```text
fastapi-inventory-simple/
├── main.py              # Starts FastAPI and serves the frontend
├── index.html           # HTML, CSS and JavaScript frontend
├── app/
│   ├── __init__.py
│   ├── database.py      # Database connection and session
│   ├── models.py        # SQLAlchemy item table
│   ├── schemas.py       # Simple Pydantic request/response models
│   ├── crud.py          # Database CRUD functions
│   └── routes.py        # FastAPI endpoints
├── requirements.txt
└── README.md
```

The project uses SQLite by default and SQLAlchemy keeps the database code reusable.

## Setup

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open:

- Simple frontend: <http://127.0.0.1:8000>
- FastAPI documentation: <http://127.0.0.1:8000/docs>

The `inventory.db` file and `items` table are created automatically.

## Endpoints

| Method | URL | Purpose |
|---|---|---|
| `GET` | `/items` | Get all items |
| `GET` | `/items?search=phone` | Search by name or category |
| `GET` | `/items/{id}` | Get one item |
| `POST` | `/items` | Add an item |
| `PUT` | `/items/{id}` | Update an item |
| `DELETE` | `/items/{id}` | Delete an item |

Example request body:

```json
{
  "name": "Wireless Mouse",
  "category": "Accessories",
  "price": 25.50,
  "quantity": 10
}
```

## Suggested video order

1. Explain API, endpoint, request and response.
2. Create and activate the virtual environment.
3. Create `app = FastAPI()` and the first `GET` endpoint.
4. Demonstrate `/docs`.
5. Introduce the small `Item` Pydantic model.
6. Create the `POST`, `GET`, `PUT` and `DELETE` endpoints.
7. Add the `search` query parameter.
8. Explain the simple 404 error using `HTTPException`.
9. Add SQLite through SQLAlchemy and explain the database session.
10. Add `index.html` and explain how `fetch()` calls the API.

The structure is intentionally small: `main.py` starts the application, while the `app` folder separates only the essential Python responsibilities. Authentication, service layers, repositories and tests can be introduced in a later video.

## Change the SQL database

The default connection is:

```text
sqlite:///./inventory.db
```

You can set the `DATABASE_URL` environment variable for another SQL database. Install its driver as well. For example, PostgreSQL can use:

```text
postgresql+psycopg://user:password@localhost/inventory
```
