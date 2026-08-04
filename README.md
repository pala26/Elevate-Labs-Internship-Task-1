# Elevate Labs DevOps Internship — Task 1

## Automate Code Deployment Using CI/CD Pipeline (GitHub Actions)

**Objective:** Set up a CI/CD pipeline to build and deploy a web app.

**Tools used:** GitHub, GitHub Actions, Node.js, Docker

## What was done

- Used an existing Next.js (Node.js-based) web application as the app to containerize and deploy
- Wrote a multi-stage `Dockerfile` to build a production-ready container image of the app
- Wrote a `docker-compose.yml` to build and run the app locally as a single service
- Created a GitHub Actions workflow at `.github/workflows/main.yml` with two jobs:
  - `build-and-test` — checks out the code, sets up Node.js, installs dependencies, and builds the app
  - `docker-build-push` — logs into Docker Hub and builds + pushes the Docker image automatically
- Configured the pipeline to trigger automatically on every push to `main`
- Stored Docker Hub credentials securely as GitHub repository secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`) rather than hardcoding them

## Result

Pipeline runs successfully and the Docker image is pushed to Docker Hub:
[hub.docker.com/r/pala29/elevate-labs-task1](https://hub.docker.com/r/pala29/elevate-labs-task1)

## Setup / run instructions

```bash
docker compose up --build
```

App will be available at:

http://localhost:3000/

## Files

- `Dockerfile`
- `docker-compose.yml`
- `.dockerignore`
- `.github/workflows/main.yml`

## Screenshots

*GitHub Actions — successful pipeline run:*

![Task 1 - Actions success](screenshots/task1-actions-success.png)

*Docker image pushed to Docker Hub:*

![Task 1 - Docker Hub repository](screenshots/task1-dockerhub.png) 