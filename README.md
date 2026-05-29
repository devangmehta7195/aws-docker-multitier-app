# Multi-Tier Application Deployment Using Docker Compose on AWS EC2

## Project Overview

This project demonstrates deployment of a containerized multi-tier application using Docker Compose on AWS EC2.

The application consists of:

* Frontend service
* Backend API service
* MongoDB database service

The project demonstrates:

* Docker containerization
* Docker Compose orchestration
* AWS EC2 deployment
* Linux administration
* Networking and port mapping
* Security group configuration
* Multi-container communication

---

# Architecture

```text
User Browser
     ↓
Frontend Container (Nginx)
     ↓
Backend API Container (Flask)
     ↓
MongoDB Container
```

---

# Technologies Used

* AWS EC2
* Ubuntu 22.04
* Docker
* Docker Compose v2
* Python Flask
* MongoDB
* Nginx
* Git
* Linux

---

# Prerequisites

Before starting, install:

* Docker
* Docker Compose
* Git

Open the following ports in AWS Security Group:

| Port  | Purpose     |
| ----- | ----------- |
| 22    | SSH         |
| 8080  | Frontend    |
| 5000  | Backend API |
| 27017 | MongoDB     |

---

# Installation Steps

## Clone Repository

```bash
git clone <repository-url>
```

## Navigate to Project Directory

```bash
cd aws-docker-multitier-app
```

## Build and Start Containers

```bash
docker compose up -d --build
```

## Verify Running Containers

```bash
docker ps
```

---

# Docker Compose Setup

The application uses Docker Compose to manage:

* Frontend service
* Backend service
* Database service

Services communicate internally using Docker networking.

---

# Access Application

## Frontend

```text
http://13.206.121.6:8080
```

## Backend API

```text
http://13.206.121.6:5000
```

---

# Screenshots

## EC2 Instance Running

![EC2](screenshots/01-ec2-instance-running.png)

## SSH Login

![SSH](screenshots/02-ssh-login.png)

## Docker Installed

![Docker](screenshots/03-docker-installed.png)

## Docker Compose Installed

![Compose](screenshots/04-docker-compose-installed.png)

## Git Installed

![Git](screenshots/05-git-installed.png)

## Docker Compose Build

![Compose Build](screenshots/06-docker-compose-up.png)

## Running Containers

![Containers](screenshots/07-running-containers.png)

## Frontend Working

![Frontend](screenshots/08-frontend-working.png)

## Backend API Working

![Backend](screenshots/09-backend-working.png)

## Container Logs

![Logs](screenshots/10-container-logs.png)

---

# Security Group Configuration

The following inbound rules were configured:

| Type       | Port  |
| ---------- | ----- |
| SSH        | 22    |
| HTTP       | 80    |
| Custom TCP | 8080  |
| Custom TCP | 5000  |
| Custom TCP | 27017 |

---

# Results

Successfully deployed a multi-tier Dockerized application on AWS EC2 using Docker Compose.

Verified:

* Frontend accessibility
* Backend API communication
* Multi-container orchestration
* Docker networking
* Cloud deployment functionality

---

# Future Improvements

* Add Nginx Reverse Proxy
* Add CI/CD Pipeline using Jenkins or GitHub Actions
* Add Terraform Infrastructure Provisioning
* Add Persistent Volumes
* Add Environment Variables
* Add Monitoring with Prometheus and Grafana
* Deploy using Kubernetes

---

# Final Project Structure

```text
aws-docker-multitier-app/
│
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/
│   ├── Dockerfile
│   └── index.html
│
├── screenshots/
│   ├── 01-ec2-instance-running.png
│   ├── 02-ssh-login.png
│   ├── 03-docker-installed.png
│   ├── 04-docker-compose-installed.png
│   ├── 05-git-installed.png
│   ├── 06-docker-compose-up.png
│   ├── 07-running-containers.png
│   ├── 08-frontend-working.png
│   ├── 09-backend-working.png
│   └── 10-container-logs.png
│
├── docker-compose.yml
│
└── README.md
```
