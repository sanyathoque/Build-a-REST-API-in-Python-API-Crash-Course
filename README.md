# Travel API — Flask REST API Crash Course

A simple CRUD REST API for travel destinations, built with **Flask** and **Flask-SQLAlchemy** (SQLite backend).

## Setup

```bash
pip install -r requirements.txt
python main.py
```

The server runs at `http://127.0.0.1:5000`. The SQLite database (`instance/travel.db`) is created automatically on first run.

## Endpoints

| Method | Route                         | Description              |
|--------|-------------------------------|--------------------------|
| GET    | `/`                           | Welcome message          |
| GET    | `/destinations`               | List all destinations    |
| GET    | `/destinations/<id>`          | Get one destination      |
| POST   | `/destinations`               | Create a destination     |
| PUT    | `/destinations/<id>`          | Update a destination     |
| DELETE | `/destinations/<id>`          | Delete a destination     |

## Example

```bash
curl -X POST http://127.0.0.1:5000/destinations \
  -H "Content-Type: application/json" \
  -d '{"destination": "Kyoto", "country": "Japan", "rating": 4.8}'
```
