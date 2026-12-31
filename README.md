# Cloud-Native GitOps Platform

A cloud-native application deployment project demonstrating containerization,
automated testing, CI/CD and GitOps-based Kubernetes deployment.

## Project Overview

This project aims to build a complete deployment workflow using modern
DevOps tools and cloud-native technologies.

## Architecture

Developer → GitHub → GitHub Actions → Docker → Container Registry
→ Kubernetes → Argo CD

## Technology Stack

- Python
- Flask
- Pytest
- Docker
- Git and GitHub
- GitHub Actions
- Kubernetes
- Helm
- Argo CD

## Current Implementation

- Flask application with health-check endpoint.
- Automated application tests using Pytest.
- Docker image creation.
- Containerized application execution.
- GitHub repository and version control.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Application status |
| `/health` | Health check |

## Run Locally

Clone the repository:

    git clone git@github.com:omkarchoudhari-eng/cloud-native-gitops-platform.git

Navigate into the project:

    cd cloud-native-gitops-platform

Create and activate a virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate

Install dependencies:

    pip install -r app/requirements.txt

Run the application:

    python app/app.py

## Run Tests

    pytest -v

## Run with Docker

Build the image:

    docker build -t cloud-native-gitops-platform:v1 .

Run the container:

    docker run -d --name gitops-app -p 5000:5000 cloud-native-gitops-platform:v1

Open:

    http://localhost:5000

## Planned Improvements

- [ ] GitHub Actions CI pipeline
- [ ] Push Docker images to GitHub Container Registry
- [ ] Kubernetes deployment using K3d
- [ ] Helm charts
- [ ] Argo CD GitOps integration
- [ ] Monitoring and observability

## Project Objective

Build a reproducible, automated and cloud-agnostic deployment platform
