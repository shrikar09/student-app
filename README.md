# Student Registration App

A React application for adding, viewing and deleting student records. The
Spring Boot backend receives requests under `/api` and persists the records
in MariaDB using Spring Data JPA. Nginx serves the built React app and forwards
API requests to the backend. Docker Compose runs all three services and keeps
database records in a named volume.

## Run locally

With Docker Compose installed, put `DB_PASSWORD` in your shell environment
or a local `.env` file, then run `docker compose up --build`. Open
http://127.0.0.1:8080 and use fictional student details. Run
`docker compose down` to stop the stack and retain the database volume.

The API supports registration, listing and deletion. This demo has no account
authentication, so keep it local and use fictional data. The Kubernetes
manifests are reference examples and require deployment-specific images,
database configuration and API routing.
