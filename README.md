# Chat Gateway

Containerized chat application with a Python backend.

## Getting started

Install Docker with Compose. Create `.env` from `.env.example`, then copy the backend settings into `.env.prod`.

Use the same database password in both files and set an independent JWT signing secret. From the repository root, run:

```sh
docker compose up --build
```

Open the frontend at `http://localhost`. The backend listens on port 8000.

## Configuration

Keep real credentials outside version control. Supply your own data and service endpoints where needed.
