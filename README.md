This repository contains a frontend + backend application fully containerized with Docker and served via Nginx reverse proxy.

📂 Project Structure
.
├── docker-compose.yml       # Orchestration of all services
├── Dockerfile.backend       # Backend build (e.g., Spring Boot / Node.js)
├── Dockerfile.frontend      # Frontend build (e.g., React / Angular)
├── nginx.conf               # Nginx reverse proxy & static file serving

⚡ Features

Frontend – Containerized React/Angular/Vue app

Backend – API container (Node.js / Spring Boot / Express / etc.)

Nginx – Serves frontend & proxies API requests (/api)

Docker Compose – Runs everything with a single command