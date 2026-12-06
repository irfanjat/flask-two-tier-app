# Flask Two-Tier App (Jenkins + Docker Demo)

A small Flask application that writes and reads a message from a local SQLite database, rendered through a simple HTML template. The repository also includes a Dockerfile and a Jenkins pipeline for build/deploy on a host with Docker installed.

## Overview

- Flask web app serves a single page (`/`).
- SQLite (`database.db`) is created/used at runtime to store and fetch a message.
- Docker image runs the app on port `5000`.
- Jenkinsfile defines a basic pipeline: clone -> build image -> run container.

## Architecture

```mermaid
flowchart LR
    U[User Browser] -->|HTTP :80/5000| C[Flask container/app]
    C --> T[templates/index.html]
    C --> D[(SQLite database.db)]
    J[Jenkins pipeline] -->|docker build/run| C
    G[GitHub repo] --> J
```

## Tech Stack

- Python / Flask
- SQLite (local file)
- Docker
- Jenkins (declarative pipeline)

## Prerequisites

- Python 3.9+ (local run)
- Docker (container run / Jenkins deploy stage)
- Jenkins on a Docker-capable host (only if using `Jenkinsfile`)

## Quick Start

### Run locally

```bash
git clone https://github.com/irfanjat/flask-two-tier-app.git
cd flask-two-tier-app
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000`.

### Run with Docker

```bash
docker build -t flask-two-tier-app .
docker run --rm -p 5000:5000 flask-two-tier-app
```

Open `http://localhost:5000`.

## Jenkins Pipeline

`Jenkinsfile` performs:

1. Checkout `main` from this repository
2. Build Docker image `flask-devops-app`
3. Replace container `flask-app` and run it with `-p 80:5000`

If you use the pipeline as-is, the app will be exposed on port `80` on the Jenkins host.

## Project Structure

```text
.
├── app.py             # Flask app + SQLite logic
├── Dockerfile         # Container image definition
├── Jenkinsfile        # CI/CD pipeline (Jenkins)
├── README.md
├── requirements.txt   # Python dependency
└── templates/
    └── index.html     # UI template
```

## Verification

Local syntax check:

```bash
python3 -m py_compile app.py
```

Manual runtime check:

```bash
python app.py
# then open http://localhost:5000
```

## Limitations

- The app inserts a new row on every page request and then reads the first row; `database.db` will grow over time.
- No automated tests, migrations, or production WSGI server configuration.
- Jenkinsfile deploy stage assumes Docker access on the Jenkins agent and maps to host port 80.
- No `.gitignore`/license included in this repository (left unchanged to avoid altering project conventions beyond safe fixes).
