# Flask + PostgreSQL with Docker Compose

LinkedIn: https://lnkd.in/p/d6-DKA83

A small multi-container web app built as the final hands-on project for Class 5 (Creating and Optimizing Dockerfile). A Flask app counts page visits and stores them in PostgreSQL. The count survives container restarts because the database lives in a Docker volume.

## What this project demonstrates

- **Docker volumes:** PostgreSQL data is stored in the `pgdata` volume, so it persists when containers are removed.
- **Multi-stage builds:** dependencies are installed in a full `python:3.12` builder stage, and only the results are copied into a slim `python:3.12-slim` final image.
- **Docker Compose:** both services are defined in one `compose.yaml` and started with a single command. The web service waits for the database's healthcheck before starting.

## Architecture

```
Browser --> web (Flask, port 5000) --> db (PostgreSQL 16) --> pgdata (Docker volume)
```

The `web` service reaches the database using the hostname `db`, which Compose provides automatically on its default network.

## Project structure

```
flask-compose/
├── app.py            # Flask app that records and counts visits
├── requirements.txt  # Flask and psycopg2-binary
├── Dockerfile        # Multi-stage build
└── compose.yaml      # web and db services, plus the pgdata volume
```

## How to run

Requirements: Docker with the Compose plugin (`docker compose version` should work).

```bash
git clone <this-repo-url>
cd flask-compose
docker compose up -d --build
```

Check that both services are running:

```bash
docker compose ps
```

Then open `http://localhost:5000` (or `http://<server-public-ip>:5000` on a cloud server). Each refresh increases the visit count.

On AWS EC2, port 5000 must be allowed in the instance's security group inbound rules.

## Testing persistence

```bash
docker compose down
docker compose up -d
```

The visit count continues from where it was. Using `docker compose down -v` would delete the volume and reset the count.

## Screenshots

**App running in the browser**
<img width="1678" height="1048" alt="app-running" src="https://github.com/user-attachments/assets/58497ad0-6a0e-463a-982c-a39e71bc0e0c" />

**Persistence test:** the count continues after `docker compose down` and `up -d`
<img width="1678" height="1048" alt="persistence-test" src="https://github.com/user-attachments/assets/e275a482-9049-486d-8f79-8a5a457d2fa9" />

**Both services running**
<img width="840" height="1002" alt="compose-ps" src="https://github.com/user-attachments/assets/ac9b1a9e-d8d6-4cee-ab98-7424408a7658" />

## Useful commands

| Command | Purpose |
|---|---|
| `docker compose up -d --build` | Rebuild the image and start in the background |
| `docker compose ps` | List running services |
| `docker compose logs -f web` | Follow the Flask logs |
| `docker compose down` | Stop and remove containers (keeps data) |
| `docker compose down -v` | Also delete the volume (erases data) |

## Lessons learned

Running this on a free-tier EC2 instance (1 GB RAM, 8 GB disk) caused a few problems worth knowing about:

- **Docker Compose missing:** Ubuntu's `docker.io` package doesn't include Compose. Install it with `sudo apt install docker-compose-v2`.
- **Server froze during the build:** the instance ran out of memory while unpacking images. Adding a swap file fixed it.
- **"No space left on device":** the full `python:3.12` builder image needs more room than an 8 GB disk has left. Resizing the EBS volume to 20 GB and running `growpart` and `resize2fs` fixed it.
- **500 Internal Server Error:** `docker compose logs web` showed the Python traceback, which pointed to a typo in an SQL statement.

## Note on credentials

The database password is written directly in `compose.yaml` to keep this learning project simple. In a real project, credentials should be kept in a `.env` file that is excluded from Git (already covered by `.gitignore`).
