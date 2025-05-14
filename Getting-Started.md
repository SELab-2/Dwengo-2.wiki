# Getting Started

## Prerequisites

Before setting up the project,
make sure you have the required tools installed.

### Recommended: Remote Development with Docker

For the best experience, we recommend using [Docker](https://docs.docker.com/) and [Docker Compose](https://docs.docker.com/compose/).

### Alternative: Local Development (Not Recommended)

If you prefer to run the project locally, you will need:

- [Node.js](https://nodejs.org/en/download) (v22.14.0)
- [Postgres](https://www.postgresql.org/download/) (v17.4)

## Installation Guide

### Using Docker (Recommended)

1. Ensure **Docker** and **Docker Compose** are installed.
2. Run the following command to **start the services**:
    ```bash
    docker compose up
    ```
    This will build and start the application's containers.
    The backend server will run on port **3000**, locally forwarded to **3001**;
    The frontend server will run on port **4200**, locally forwarded to **4201**.

3. To **stop the services**, use:
    ```bash
    docker compose down
    ```

4. If you encounter dependency issues, try **rebuilding the application**:
    ```bash
    docker compose down
    docker system prune -f -a # add `--volumes` to remove existing databases
    docker compose up
    ```
    This removes the old containers and images before starting fresh.

### Manual Setup (Not Recommended)

1. Install **Node.js** and **PostgreSQL**
2. Run the following command in both the **frontend** and **backend** directories:
    ```bash
    npm install
    ```
    This installs the required dependencies

3. Ensure PostgreSQL is running.
4. Build and start both applications:
    ```bash
    npm run build
    npm run start
    ```

## Folder structure

```bash
.
├── backend
├── frontend
└── scripts
```

Our project is structured into **two main applications**:

- `backend/` contains all backend-related code and services.
- `frontend/` houses the frontend application.
- `scripts/` includes development scripts for automating tasks.
The scripts are **not required** for running or developing the project,
but were useful during development.

At the root level,
you'll also find **high-level project files**, including **Docker** and **Docker Compose** configurations.

## Issues

If you find a problem of which you are convinced it is caused by our application,
make sure to post an issue and assign the [relevant persons in our team](https://github.com/SELab-2/Dwengo-2/wiki#meet-the-team).
Be sure to specify:

- the branch you're working on
- your OS/whether you are working inside the containers
- screenshot or error stack trace
