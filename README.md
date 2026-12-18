# Secure Web Application Deployment using DevSecOps and VAPT

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Flask](https://img.shields.io/badge/Framework-Flask-black)
![Docker](https://img.shields.io/badge/Container-Docker-blue)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5)
![Security](https://img.shields.io/badge/Security-DevSecOps-red)

## Overview

This project demonstrates the implementation of a **DevSecOps CI/CD pipeline** to build, test, scan, containerize, and deploy a secure Flask web application.

It integrates security testing into the software development lifecycle using SAST, dependency and container vulnerability scanning, and DAST.

The application is containerized using Docker and deployed on a Kubernetes cluster (K3s) hosted on AWS EC2. GitHub Actions automates the CI/CD workflow.

## Objectives

- Automate application build, testing, and deployment.
- Integrate security checks into the CI/CD pipeline.
- Identify source-code vulnerabilities using SAST.
- Scan dependencies and Docker images for vulnerabilities.
- Perform dynamic application security testing.
- Deploy and manage the application using Kubernetes.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3.12 |
| Web Framework | Flask |
| CI/CD | GitHub Actions |
| Code Repository | Git & GitHub |
| SAST | SonarCloud |
| Dependency & Image Scanning | Trivy |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | K3s / Kubernetes |
| Cloud Infrastructure | AWS EC2 |
| DAST | OWASP ZAP |
| Monitoring | Prometheus & Grafana |

## Architecture

```text
          Developer
              |
              v
        GitHub Repository
              |
              v
       GitHub Actions CI/CD
              |
       +------+------+
       |             |
       v             v
    SAST Scan    Dependency Scan
   SonarCloud       Trivy
       |             |
       +------+------+
              |
              v
        Docker Build
              |
              v
       Trivy Image Scan
              |
              v
        Docker Hub
              |
              v
       Kubernetes (K3s)
          AWS EC2
              |
              v
       Flask Web Application
              |
              v
        OWASP ZAP (DAST)
```

## CI/CD Pipeline

The pipeline automates the following stages:

1. **Source Code Management:** Developers push application changes to the GitHub repository.
2. **SAST – SonarCloud:** Analyzes source code to identify bugs, vulnerabilities, and code-quality issues.
3. **Dependency Scanning – Trivy:** Checks project dependencies and filesystem for known vulnerabilities and exposed secrets.
4. **Docker Build:** Builds a container image of the Flask application.
5. **Container Image Scanning – Trivy:** Scans the Docker image for known vulnerabilities.
6. **Image Publishing:** Pushes the validated image to Docker Hub.
7. **Deployment:** Deploys the application to the K3s Kubernetes cluster running on AWS EC2.
8. **DAST – OWASP ZAP:** Performs dynamic security testing against the running application.

## Security Tools

### SonarCloud – SAST
Performs Static Application Security Testing by analyzing source code without executing the application.

### Trivy – Vulnerability Scanning
Scans source dependencies, filesystem contents, and Docker images for known vulnerabilities and security issues.

### OWASP ZAP – DAST
Performs Dynamic Application Security Testing by interacting with the running web application to identify potential security vulnerabilities.

## Application Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Returns application welcome message |
| `/health` | GET | Application health check |
| `/greet?name=Akash` | GET | Returns a personalized greeting |

Example response:

```json
{
  "message": "Hello from a secure Flask app"
}
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/ITISS-hue/devsecops.git
cd devsecops
```

### 2. Install dependencies

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Run the application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:8080
```

## Run Using Docker

### 1. Build the Docker image

```bash
docker build -t devsecops-app .
```

### 2. Run the container

```bash
docker run -d -p 8080:8080 --name devsecops-container devsecops-app
```

### 3. Verify the application

```bash
curl http://localhost:8080
```

## Kubernetes Deployment

The application is deployed on a K3s Kubernetes cluster hosted on AWS EC2.

### Check cluster resources

```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
```

### Apply Kubernetes manifests

```bash
kubectl apply -f k8s/
```

### Access the application

The application is exposed using a Kubernetes NodePort service.

```text
http://<EC2-PUBLIC-IP>:30080
```

The application listens internally on port `8080`.

## Environment Configuration

GitHub Actions requires the appropriate secrets for authenticated operations.

| Secret | Purpose |
|---|---|
| `SONAR_TOKEN` | SonarCloud authentication |
| `KUBECONFIG_DATA` | Kubernetes cluster access |
| Docker Hub credentials | Container registry authentication, if required by the workflow |

**Important:** Never commit access tokens, passwords, private keys, or Kubernetes configuration containing credentials to the repository.

## Project Structure

```text
devsecops/
│
├── .github/
│   └── workflows/       # GitHub Actions CI/CD workflows
│
├── k8s/                 # Kubernetes deployment manifests
│
├── tests/               # Application tests
│
├── app.py               # Flask application
├── Dockerfile           # Container image configuration
├── requirements.txt     # Python dependencies
├── sonar-project.properties
└── README.md
```

## Key Learning Outcomes

- Implemented an automated CI/CD pipeline using GitHub Actions.
- Integrated SAST, dependency scanning, and container security scanning.
- Built and managed Docker images.
- Deployed a containerized application using Kubernetes (K3s).
- Configured application exposure through Kubernetes NodePort.
- Performed DAST using OWASP ZAP.
- Worked with AWS EC2 infrastructure and deployment troubleshooting.

## Future Enhancements

- Implement automated security-gate enforcement.
- Integrate Kubernetes network policies and RBAC.
- Add centralized logging and monitoring.
- Introduce automated vulnerability reporting.
- Implement image signing and container supply-chain security.

## Contributors

**ITISS Project Team**

Developed as part of the PG Certificate in IT Infrastructure, Systems & Security (ITISS) project.

---

**Repository:** https://github.com/ITISS-hue/devsecops

