# Day 1 API

A FastAPI application with in-memory item storage.

## Endpoints

- GET /health — health check
- POST /items — create an item
- GET /items/{id} — get item by ID
- GET /items — list all items

## Running locally

```bash
uv venv
source .venv/Scripts/activate
uvicorn main:app --reload
```
