# React + Vite

# DevOps Project - Minimal example apps

This archive contains minimal frontend (React) and backend (Spring Boot) example applications,
plus helper scripts to be used with the Docker Compose and GitLab CI/CD configuration you already have.

## Frontend
- Path: frontend/
- Build: `npm install && npm run build`
- Runs as static files served by nginx in the Dockerfile

## Backend
- Path: backend/
- Build with Maven: `mvn clean package -DskipTests`
- Produces a jar in target/ which the Dockerfile copies

## Healthcheck
- scripts/healthcheck.sh : simple checks for nginx and backend

## How to use locally
1. Build backend jar: from backend/ `mvn clean package -DskipTests`
2. Build frontend: from frontend/ `npm install && npm run build`
3. Start docker-compose: `docker-compose up -d --build`

