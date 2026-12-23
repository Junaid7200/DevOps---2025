# DevOps 2025

My work for a 6-week DevOps internship module in 2025 (task sheet: `DevOps.docx.pdf`). It goes from Docker basics and shell scripting to CI/CD with GitHub Actions, Docker Compose and Kubernetes, infrastructure as code with Terraform and Ansible, monitoring with Prometheus and Grafana, and a capstone that deploys a React + Django + PostgreSQL app with monitoring.

## What is inside

| Folder | What it covers |
| --- | --- |
| `week1/` | Notes on what DevOps is, running an Nginx container with Docker Compose, and a shell script that creates a small HTML/CSS/JS project. |
| `week2/` | Notes on CI/CD, a Node.js backend and static frontend, each with a Dockerfile, run together with Docker Compose. |
| `week3/project/` | A React (Vite, TypeScript) frontend, Django backend and PostgreSQL database run with Docker Compose, plus Kubernetes deployment YAML for all three. |
| `week4/` | Terraform for an AWS EC2 instance with a security group (`main.tf`), Ansible playbooks to install Apache and deploy a Docker container, and a write-up comparing Ansible, Puppet, Chef and Terraform. |
| `week5/` | A Dockerized Node.js app used by the CI/CD pipeline, with screenshots of the pipeline and monitoring setup. |
| `week6/` | Capstone: a student management app (React + TypeScript frontend, Django REST Framework backend with metrics from django-prometheus, PostgreSQL) with health checks, Prometheus and Grafana provisioning, Terraform (Docker provider) for networks and volumes, and a demo video. |
| `.github/workflows/` | `ci-cd.yml` builds the week 5 image, runs and smoke-tests the container, then pushes it to Docker Hub; `linter.yml` runs GitHub Super-Linter on every push. |
| `docker-compose.yml`, `prometheus.yml` | Monitoring stack for week 5: the app, Prometheus, Grafana and Node Exporter. |

## Tech

Docker, Docker Compose, Kubernetes, GitHub Actions, Docker Hub, Terraform, Ansible, AWS EC2, Prometheus, Grafana, Node Exporter, Bash, Node.js, React, TypeScript, Vite, Django, Django REST Framework, PostgreSQL.

## How to run

Capstone app with monitoring:

```bash
cd week6
docker compose up --build
```

Then open the frontend on port 5173, the backend on port 8000, Prometheus on port 9090 and Grafana on port 3000.

Week 5 monitoring stack (uses the image pushed by the CI/CD workflow):

```bash
docker compose up
```

The CI/CD workflow needs `DOCKER_USERNAME` and `DOCKER_PASSWORD` set as repository secrets. The Terraform and Ansible files in `week4/` need your own AWS credentials and inventory.
