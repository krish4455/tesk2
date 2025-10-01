# tesk2 Project

This repository contains a Python application containerized with Docker and automated using GitHub Actions to build and push Docker images.

---

## Project Structure



---

## Prerequisites

- Docker installed
- Docker Hub account (or GitHub Container Registry)
- GitHub repository

---

## Docker Usage

### Build Docker Image
```bash
docker build -t <docker-username>/tesk2:latest .

docker run -p 8000:8000 <docker-username>/tesk2:latest

docker-compose up --build

