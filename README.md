# Tiny Local Service

A small HTTP service packaged with Docker Compose. It uses only Python's standard library.

## Run

Install Docker Desktop (or Docker Engine with the Compose plugin), then run:

```sh
docker compose up --build
```

Open `http://localhost:8080/health`. A healthy response is `{"status": "ok"}`. The sample endpoint is `http://localhost:8080/api/greeting`; unknown paths return JSON 404s. Compose restarts the service after a crash and reports its health using `/health`.

Stop with `Ctrl+C` (or `docker compose down`).

## Check the service

With Python 3.12 or newer, run the tests locally:

```sh
python -m unittest -v
```

## One thing I'd change

For a larger service, I'd add structured logging and graceful request draining before rolling out updates. This example favors a tiny dependency-free footprint over production observability.
