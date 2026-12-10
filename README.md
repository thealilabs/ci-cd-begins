# CI/CD Hands-on Project — Jenkins & Docker

## Project Overview

This project demonstrates the implementation of a Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins and Docker** to build and deploy a mini-game web application on an Ubuntu server.

The project automates the process of fetching application code from GitHub, validating Docker, building a Docker image, and deploying the updated application through Jenkins pipelines.

The end-to-end workflow was tested successfully by modifying the application from **V1 to V2**, triggering the CI and CD pipelines, and verifying that the updated version was accessible through the browser.

## Technologies Used

- **Git & GitHub** – Source code management and version control.
- **Jenkins** – CI/CD pipeline automation.
- **Docker** – Containerization of the web application.
- **Ubuntu Linux** – Server environment for Jenkins and Docker.
- **HTML** – Web application frontend.
- **Nginx** – Web server used to serve the application.

## Project Architecture

```text
        GitHub Repository
                |
                ▼
          Jenkins CI
                |
        Clone Repository
                |
        Docker Validation
                |
        Build Docker Image
                |
                ▼
        Local Docker Image
          linux-webapp:v1
                |
                ▼
           Jenkins CD
                |
        Docker Validation
                |
        Stop & Remove
        Existing Container
                |
                ▼
        Deploy Updated Image
                |
                ▼
        Running Docker Container
                |
                ▼
          Web Application
          Server-IP:8080
```

## Repository Structure

```text
ci-cd-begins/
│
├── CICD/
│   ├── Ci/
│   │   └── JenkinsFile
│   │
│   └── Cd/
│       └── JenkinsFile
│
├── Dockerfile
├── index.html
└── README.md
```

## Phase 1 — Web Application & Docker

### 1. Clone the Repository

```bash
git clone https://github.com/thealilabs/ci-cd-begins.git
cd ci-cd-begins
```

### 2. Build the Docker Image

```bash
docker build -t linux-webapp:v1 .
```

Verify the image:

```bash
docker images
```

### 3. Run the Docker Container

```bash
docker run -d --name web-app -p 8080:80 linux-webapp:v1
```

Verify the running container:

```bash
docker ps
```

Access the application:

```text
http://<server-ip>:8080
```

## Phase 2 — CI/CD Automation Using Jenkins

Before running the pipelines, Jenkins must have permission to communicate with Docker.

### Configure Jenkins Docker Permissions

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify Docker access:

```bash
sudo -u jenkins docker info
```

### Part A — Continuous Integration (CI)

The CI pipeline automates the initial stages of the application build process.

**Pipeline Stages:**

1. Clone the GitHub repository.
2. Validate Docker installation and availability.
3. Verify the project files and Dockerfile.
4. Build the Docker image locally.
5. Verify the generated Docker image.

**Jenkins Job:** `web-app-ci`

The pipeline is maintained in:

```text
CICD/Ci/JenkinsFile
```

**Validate the Docker image:**

```bash
docker images
```

### Part B — Continuous Deployment (CD)

The CD pipeline automates the deployment of the latest locally available Docker image.

**Pipeline Stages:**

1. Validate Docker availability.
2. Stop the existing application container.
3. Remove the previous container.
4. Deploy a new container using the latest Docker image.

**Jenkins Job:** `web-app-cd`

The pipeline is maintained in:

```text
CICD/Cd/JenkinsFile
```

**Validate the deployment:**

```bash
docker ps
```

Test the application locally:

```bash
curl http://localhost:8080
```

## Phase 3 — End-to-End Testing (V1 to V2)

To verify the complete CI/CD workflow, the application was updated from V1 to V2.

**Steps Performed:**

1. Modified the application source code.
2. Committed and pushed the updated code to GitHub.
3. Triggered the Jenkins CI pipeline to fetch the latest code and build the updated Docker image.
4. Triggered the Jenkins CD pipeline to replace the existing container.
5. Refreshed the browser and verified that the updated application was successfully deployed.

**Result:** The application was successfully updated from V1 to V2 through the Jenkins CI/CD workflow.

## Important Notes

- Jenkins and Docker must run on the same Docker server for this local-image deployment workflow.
- Both CI and CD pipelines use the locally available Docker image.
- Docker Hub integration and image pushing are not included in this project.
- Jenkins and Docker should be installed and configured before executing the pipelines.

## What I Learned

Through this hands-on project, I gained practical experience with:

- Understanding Continuous Integration and Continuous Deployment.
- Creating and executing Jenkins Declarative Pipelines.
- Writing Jenkinsfiles using Groovy-based pipeline syntax.
- Integrating GitHub with Jenkins.
- Building Docker images through Jenkins.
- Managing Docker containers through automated pipelines.
- Deploying updated application versions using CI/CD.
- Understanding the end-to-end application deployment workflow.

## Project Status

**Completed** — Successfully implemented and tested the Jenkins and Docker CI/CD workflow, including application updates from V1 to V2.

---

**Author:** [thealilabs](https://github.com/thealilabs)

**Repository:** [ci-cd-begins](https://github.com/thealilabs/ci-cd-begins)
