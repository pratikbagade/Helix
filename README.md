# HelixEMR — End-to-End DevOps CI/CD Project

## Project Overview

HelixEMR is a Java-based Electronic Medical Records application. This project demonstrates an end-to-end DevOps workflow using AWS, Jenkins, Maven, Docker and Docker Compose.

The objective was to automate application build, testing, containerization and deployment.

## Architecture

Developer → GitHub → Jenkins → Maven Build & Test → Docker Image → Docker Compose → AWS EC2

### Technology Stack

- **Cloud:** AWS EC2
- **Operating System:** Ubuntu 24.04
- **CI/CD:** Jenkins
- **Source Control:** Git and GitHub
- **Build Tool:** Maven
- **Application:** Java / Spring Boot
- **Containerization:** Docker
- **Orchestration:** Docker Compose
- **Database:** MariaDB 10.11

## CI/CD Pipeline

1. Developer pushes code to GitHub.
2. Jenkins detects repository changes using Poll SCM.
3. Jenkins checks out the source code.
4. Maven builds the application and runs tests.
5. Jenkins verifies the generated WAR artifact.
6. Docker builds a multi-stage application image.
7. The image is tagged using the Jenkins build number.
8. Docker Compose deploys the application and MariaDB on EC2.
9. Application availability is verified.

## Deployment Architecture

The application and database run as separate Docker containers on the same EC2 instance.

- Helix application: Port 8080
- Jenkins: Port 8081
- MariaDB: Internal Docker network
- Persistent database storage: Named Docker volume

## Rollback

Previously built application images are retained with versioned tags.

Example rollback command:

```bash
TAG=11 docker compose \
  --env-file /opt/helix/.env \
  -f /opt/helix/docker-compose.deploy.yml \
  up -d --no-build
```

Replace `11` with the required previous build number.

Database schema compatibility must be checked before rolling back application versions.

## Security Considerations

- Application credentials are stored in an EC2-side `.env` file.
- `.env` is excluded from Git.
- Database port is not publicly exposed.
- EC2 security group restricts administrative access.
- Jenkins build retention is configured to control disk usage.

## Verification

The deployment was verified by:

- Successful Jenkins pipeline execution.
- Successful Docker image creation.
- Running application and database containers.
- HTTP 200 response from the application login endpoint.
- MariaDB persistent volume verification.
- Application availability after database container restart.

## Future Improvements

- Amazon ECR integration.
- HTTPS using a reverse proxy and domain.
- Jenkins credentials management.
- Automated health checks and rollback.
- Infrastructure as Code using Terraform.
- Monitoring using Prometheus and Grafana.

---

**Project:** HelixEMR DevOps CI/CD  
**Repository:** https://github.com/pratikbagade/Helix
