# DevOps CI/CD Monitoring Project

A hands-on DevOps project built from scratch to practice Docker, Docker Compose, NGINX, Ansible, Jenkins, Prometheus, Grafana, and Git.

## Project Overview

This project demonstrates a complete local DevOps workflow:

```text
Code → Build → Test → Deploy → Monitor
```

The application is a simple HTML web app served by NGINX inside a Docker container. It is deployed manually with Docker Compose, automated with Ansible, monitored with Prometheus and Grafana, and deployed automatically through a Jenkins CI/CD pipeline.

## Tools Used

- Linux / Ubuntu
- Git
- Docker
- Docker Compose
- NGINX
- Ansible
- Jenkins
- Prometheus
- Node Exporter
- Grafana

## Architecture

```text
Git Repository
     ↓
Jenkins Pipeline
     ↓
Docker Build
     ↓
Docker Image Test
     ↓
Docker Deployment
     ↓
Running Web Application

Monitoring:
Node Exporter → Prometheus → Grafana
```

## Running Services

```text
App through NGINX:       http://localhost
App with Docker Compose: http://localhost:8081
Jenkins deployment:      http://localhost:8082
Jenkins:                 http://localhost:8080
Prometheus:              http://localhost:9090
Grafana:                 http://localhost:3000
Node Exporter:           http://localhost:9100
```

## Project Structure

```text
new-devops/
├── ansible/
│   ├── inventory.ini
│   └── deploy.yml
├── app/
│   └── index.html
├── monitoring/
│   └── prometheus/
│       └── prometheus.yml
├── nginx/
│   └── default.conf
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Docker

Build the image:

```bash
docker build -t new-devops:1.4 .
```

Run manually:

```bash
docker run -d --name new-devops -p 8081:80 new-devops:1.4
```

Check running containers:

```bash
docker ps
```

Test the app:

```bash
curl http://localhost:8081
```

## Docker Compose

Start the full stack:

```bash
docker compose up -d
```

Stop the stack:

```bash
docker compose down
```

Check services:

```bash
docker compose ps
```

## NGINX Reverse Proxy

NGINX is used as a reverse proxy in front of the web application.

The app can be accessed through:

```text
http://localhost
```

The NGINX config forwards requests to the web service:

```nginx
location / {
    proxy_pass http://web:80;
}
```

## Ansible Deployment

Test Ansible connection:

```bash
ansible all -i ansible/inventory.ini -m ping
```

Deploy the app:

```bash
ansible-playbook -i ansible/inventory.ini ansible/deploy.yml
```

The Ansible playbook removes the old container and runs a new container from the selected Docker image.

## Jenkins Pipeline

The Jenkins pipeline performs the following stages:

1. Checkout from Git
2. Docker image build
3. NGINX image test
4. Container deployment

The Jenkins-deployed app runs on:

```text
http://localhost:8082
```

Example pipeline flow:

```text
Git commit
   ↓
Jenkins build
   ↓
Docker image new-devops:1.4
   ↓
Test NGINX config
   ↓
Deploy container new-devops-jenkins
```

## Monitoring

Prometheus collects metrics from:

- Prometheus itself
- Node Exporter

Grafana is used to visualize:

- Service availability
- CPU usage

Prometheus URL:

```text
http://localhost:9090
```

Grafana URL:

```text
http://localhost:3000
```

Default Grafana login for local practice:

```text
admin / admin
```

Useful Prometheus queries:

```promql
up
```

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

## Version History

```text
v1.0 - Initial Docker app
v1.1 - Ansible deployment update
v1.2 - Git feature branch deployment
v1.3 - Jenkins pipeline deployment
v1.4 - Automated Jenkins deployment
```

## Git History Example

```text
deploy version 1.4 with jenkins
add jenkins pipeline
add prometheus grafana monitoring
deploy version 1.2 with ansible
create docker nginx ansible devops app
```

## What I Learned

- Difference between Docker images and containers
- How to expose services with Docker ports
- How to use Docker Compose for multi-container environments
- How NGINX works as a reverse proxy
- How Ansible automates deployment
- How Jenkins builds, tests, and deploys applications
- How Prometheus and Grafana provide monitoring
- How Git branches and commits support DevOps workflows

## Screenshots to Add

Recommended screenshots for the GitHub repository:

- Application running in browser
- Jenkins successful pipeline build
- Prometheus targets page showing services UP
- Grafana dashboard
- `docker ps` output
- Git commit history

## Future Improvements

- Push Docker images to Docker Hub
- Add GitHub webhook trigger for Jenkins
- Add SonarQube code quality analysis
- Add alerting with Prometheus Alertmanager
- Add HTTPS with Let's Encrypt
- Deploy to a real cloud server
