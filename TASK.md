# Actions Waleed – CI/CD Pipeline

A full-stack project demonstrating Docker containerization and automated CI/CD pipelines using GitHub Actions.

## Tech Stack

- React
- Spring Boot
- Java 21
- Node.js 22
- Maven
- Docker & Docker Compose
- PostgreSQL
- GitHub Actions
- Vercel

## Project Structure

```text
actions-waleed/
├── .github/
│   └── workflows/
│       ├── frontend-cicd.yaml
│       └── backend-cicd.yaml
├── frontend/
│   ├── Dockerfile
│   └── vercel.json
├── backend/
│   ├── Dockerfile
│   └── vercel.json
├── compose.yaml
└── README.md
```

## Run Locally

Clone the repository:

    git clone https://github.com/waleedansarii/actions-waleed.git
    cd actions-waleed

Build and start services:

    docker compose up --build

Stop services:

    docker compose down

## CI/CD Pipelines

Two independent GitHub Actions workflows:

**Frontend Pipeline**
- Set up Node.js
- Install dependencies
- Run tests
- Build React application
- Build Docker image
- Deploy to Vercel

**Backend Pipeline**
- Set up Java
- Resolve Maven dependencies
- Run tests
- Build Spring Boot application
- Build Docker image
- Deploy to Vercel

## Workflow Triggers

- Path-based filtering Push
- Pull request validation
- Automatic deployment on changes merged into main
- Manual execution using workflow_dispatch

## Deployment

- Frontend: Vercel Container Runtime
- Backend: Vercel Container Runtime
- Database: External PostgreSQL (Neon)

Vercel automatic Git deployments are disabled. Deployments are managed through GitHub Actions using Vercel CLI.

## GitHub Secrets

Configure deployment credentials under:

Settings → Secrets and variables → Actions

- VERCEL_TOKEN
- VERCEL_ORG_ID
- VERCEL_PROJECT_ID one for frontend & backend each

## Live URLs

- Frontend: https://frontend-gamma-snowy-90.vercel.app/
- Backend: https://actions-waleed-backend.vercel.app/actuator/health, https://actions-waleed-backend.vercel.app/api/todos
