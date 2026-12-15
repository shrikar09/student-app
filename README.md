# Student Registration App

A React application for adding, viewing and deleting student records. The
Spring Boot backend receives requests under `/api` and persists the records
in MariaDB using Spring Data JPA. Nginx serves the built React app and forwards
API requests to the backend. Docker Compose runs all three services and keeps
database records in a named volume.

## AWS deployment architecture

![Student App architecture with an Ubuntu EC2 host and an Amazon RDS database](https://github.com/user-attachments/assets/a52ef8ae-38cb-4e81-be4c-c3826ce6745a)

The browser loads the React frontend from Nginx on Ubuntu EC2. Nginx forwards `/api` requests to Spring Boot on the same instance. Spring Boot reads and writes student records in Amazon RDS for MariaDB.

1. Launch an Ubuntu EC2 instance and create an RDS for MariaDB instance. Allow database connections from the EC2 security group.
2. Connect to MariaDB from EC2. Create the `student_db` database, apply [the schema](Database/init.sql) with a setup account and grant the application user access to that database.
3. In `Backend/`, install Java 17 and Maven. Set `DB_URL` to the RDS JDBC endpoint and supply `DB_USERNAME` and `DB_PASSWORD` at runtime. [application.properties](Backend/src/main/resources/application.properties)
4. Run `mvn clean package -DskipTests` and start the backend with `java -jar target/student-app.jar`.
5. In `Frontend/`, install Node.js and npm, run `npm ci` and `npm run build`, then serve `dist/` through Nginx. Configure the EC2 Nginx vhost to forward `/api/` to the backend on port 8080. The frontend already uses the relative `/api` URL in [userService.js](Frontend/src/api/userService.js).

This section documents the intended AWS setup. Use fictional records in the demo.

## Local request flow

```mermaid
flowchart LR
  Browser["Browser with React"] --> Nginx["Nginx frontend"]
  Nginx -->|API requests| API["Spring Boot"]
  API -->|Spring Data JPA| DB["MariaDB"]
  DB --- Volume["Named Docker volume"]
```

Nginx serves the frontend and proxies API requests. Docker Compose runs the frontend, backend and database locally.

## Run locally

With Docker Compose installed, put `DB_PASSWORD` in your shell environment
or a local `.env` file, then run `docker compose up --build`. Open
http://127.0.0.1:8080 and use fictional student details. Run
`docker compose down` to stop the stack and retain the database volume.

The API supports registration, listing and deletion. This demo has no account
authentication, so keep it local and use fictional data. The Kubernetes
manifests are reference examples and require deployment-specific images,
database configuration and API routing.
