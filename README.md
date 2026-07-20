# Atlas

Django project managed with [uv](https://docs.astral.sh/uv/), with PostgreSQL via Docker.

## Structure

```
backend/     # Django project (manage.py, config/, apps/)
docker/      # Dockerfile
docs/        # documentation
```

## Running with Docker (recommended)

```
cp .env.example .env   # adjust values if needed
docker compose up -d
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

The app runs at http://localhost:8000. Health check available at http://localhost:8000/health/.

## Running locally without Docker

Requires an accessible PostgreSQL instance and `POSTGRES_HOST=localhost` in `.env` (at the repo root).

```
cd backend
uv sync
uv run manage.py migrate
uv run manage.py runserver
```

## Dev tools

Run from inside `backend/`:

```
uv run ruff check .      # lint
uv run ruff format .     # format
uv run pytest             # tests
```
