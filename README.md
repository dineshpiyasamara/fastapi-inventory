# FastAPI Inventory Project

```text
fastapi-inventory/
├── main.py              # Starts FastAPI and serves the frontend
├── index.html           # HTML, CSS and JavaScript frontend
├── app/
│   ├── __init__.py
│   ├── data.py          # Sample Data
│   ├── schemas.py       # Simple Pydantic request/response models
│   ├── utils.py         # CRUD functions
│   └── routes.py        # FastAPI endpoints
├── requirements.txt
└── README.md
```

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

- Frontend: <http://127.0.0.1:8000>
- FastAPI documentation: <http://127.0.0.1:8000/docs>

## Endpoints

| Method | URL | Purpose |
|---|---|---|
| `GET` | `/items` | Get all items |
| `GET` | `/items?search=mouse` | Search by name or category |
| `GET` | `/items/{id}` | Get one item |
| `POST` | `/items` | Add an item |
| `PUT` | `/items/{id}` | Update an item |
| `DELETE` | `/items/{id}` | Delete an item |

Example request body:

```json
{
  "name": "Wireless Mouse",
  "price": 2550,
  "quantity": 10
}
```