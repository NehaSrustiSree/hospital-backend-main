This folder contains Docker support for the Spring Boot backend. The Docker setup builds the application inside the container and runs it — no host volumes are mounted.

Quick steps (PowerShell):

1. Build image with Docker:

   docker build -t event-management-backend:latest .

2. Run the container:

   docker run --rm -p 8080:8080 --name event-backend event-management-backend:latest

Or use docker-compose (builds and starts MySQL + backend):

   docker-compose up --build

Notes:
- The Dockerfile performs a multi-stage build: Maven build stage + JRE runtime stage.
- The provided `docker-compose.yml` intentionally does not mount host volumes (per request). It includes a MySQL service for local testing.
- Set production credentials and secrets via a secrets manager or environment variables when deploying to staging/production.
