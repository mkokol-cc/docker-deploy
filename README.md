# docker-deploy — Sistema de Stock, packaged with Docker Compose

Deployment bundle for the **Sistema de Stock** full stack application: a Spring Boot API, an Angular front end and a PostgreSQL database orchestrated with Docker Compose.

> Part of the Stock ecosystem (backend and frontend repositories are currently private; links will be added when they are published).

## Services

```mermaid
flowchart LR
  B[Browser] -->|4200| A[angular_app<br/>Angular 17 · ng serve]
  B -->|8080| J[java_app<br/>Spring Boot 3.2 · Java 17]
  J -->|5432| D[(java_db<br/>postgres:12)]
```

| Service | Build | Port | Notes |
|---|---|---|---|
| `angular_app` | `./angular/dockerfile` (node image, `npm install` + `npm run build`, then `npm start`) | 4200 | Starts `ng serve --host 0.0.0.0`; the API URL is set in `angular/src/environments/environment.prod.ts` |
| `java_app` | `./dockerfile` (`openjdk:17-jdk-alpine`) | 8080 | Runs the prebuilt `target/sistema-stock-0.0.1-SNAPSHOT.war` |
| `java_db` | `postgres:12` image | 5432 | Credentials passed via compose environment |

The API reads `DATABASE_URL`, `DATABASE_USERNAME` and `DATABASE_PASSWORD` from the environment, so the same artifact runs against a local or containerized database.

## Application

Spring Boot 3.2.4 / Java 17 (WAR packaging), Spring Data JPA, Spring Security with JWT (JJWT), PostgreSQL. Controllers cover `Articulo`, `GrupoArticulo`, `Combo`, `Cliente`, `Venta`, `DetalleVenta`, `Usuario`, `Rol`, `Perfil` and login. Angular 17 front end.

## Run

```bash
docker compose up --build
# Frontend: http://localhost:4200   API: http://localhost:8080
```

I did not execute this command while preparing this documentation (no Docker daemon was available). It follows directly from `docker-compose.yml` and both Dockerfiles.

## Known limitations

- The backend image copies a **prebuilt WAR** committed under `target/`; there is no multi-stage build, so the image is only as current as that artifact.
- The Angular container runs the development server, not a static production build behind a web server.
- Database credentials are literals in `docker-compose.yml`; move them to an `.env` file (not committed) for anything beyond local use.
- `target/`, `bin/` and IDE files are tracked in Git and should be ignored.
- Schema is managed by Hibernate (`ddl-auto=update`); no migration tool.

## Suggested next steps (not done)

Multi-stage Dockerfile (Maven build → slim JRE), `nginx` for the SPA, `.env.example`, healthchecks and `depends_on: condition: service_healthy`.
