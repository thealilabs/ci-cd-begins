# CI/CD Hands-on Project — Jenkins & Docker

## Project Overview

This project demonstrates the implementation of a Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins and Docker** to build and deploy a mini-game web application on an Ubuntu server.

The project integrates GitHub, Jenkins, and Docker to automate the application build and deployment process.

Initially, the CI and CD pipelines were created and tested manually to understand each stage of the build and deployment workflow.

After successfully testing both pipelines, the workflow was automated using **GitHub Webhooks**. Whenever new code is pushed to GitHub, the webhook notifies Jenkins and automatically triggers the CI pipeline.

Once all CI stages execute successfully, the CI pipeline automatically triggers the CD pipeline, which deploys the updated application.

The complete workflow was tested by updating the application from **V1 to V2** and verifying the updated version through a web browser.

## Technologies Used

- **Git & GitHub** – Source code management and version control.
- **Jenkins** – CI/CD pipeline automation.
- **GitHub Webhooks** – Automatic triggering of Jenkins CI after GitHub pushes.
- **Docker** – Containerization of the web application.
- **Ubuntu Linux** – Server environment for Jenkins and Docker.
- **HTML** – Web application frontend.
- **Nginx** – Web server used to serve the application.

## Project Architecture

```text
                  GitHub Repository
                          |
                       Git Push
                          |
                          ▼
                   GitHub Webhook
                          |
                   Automatic Trigger
                          |
                          ▼
                     Jenkins CI
                          |
                  Checkout Repository
                          |
                  Docker Validation
                          |
                  Build Docker Image
                          |
                  Verify Docker Image
                          |
                          ▼
                  Trigger Jenkins CD
                          |
                          ▼
                     Jenkins CD
                          |
                  Docker Validation
                          |
                Stop Existing Container
                          |
                Remove Existing Container
                          |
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
│   ├── CI/
│   │   └── JenkinsFile
│   │
│   └── CD/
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

## Phase 2 — Jenkins & Docker Configuration

Jenkins and Docker were installed and configured on an Ubuntu server.

Before executing the pipelines, Jenkins was granted permission to communicate with Docker.

### Configure Jenkins Docker Permissions

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify Docker access:

```bash
sudo -u jenkins docker info
```

### Jenkins Job Structure

A Jenkins folder named `CI-CD` was created with two pipeline jobs:

- **CI** – Continuous Integration.
- **CD** – Continuous Deployment.

Both jobs use **Pipeline script from SCM** to retrieve their Jenkinsfiles directly from the GitHub repository.

## Phase 3 — Continuous Integration (CI)

The CI pipeline automates the application build process.

**Jenkins Job:** `CI-CD/CI`

**Jenkinsfile Location:**

```text
CICD/CI/JenkinsFile
```

**Pipeline Stages:**

1. Clone the GitHub repository into the Jenkins workspace.
2. Validate Docker installation and availability.
3. Verify project files and the Dockerfile.
4. Build the Docker image locally.
5. Verify the generated Docker image.
6. Trigger the CD pipeline after successful execution of all CI stages.

**Docker Image:**

```text
linux-webapp:v1
```

Verify the generated image:

```bash
docker images
```

## Phase 4 — Continuous Deployment (CD)

The CD pipeline automates the deployment of the Docker image created by the CI pipeline.

**Jenkins Job:** `CI-CD/CD`

**Jenkinsfile Location:**

```text
CICD/CD/JenkinsFile
```

**Pipeline Stages:**

1. Validate Docker availability.
2. Stop the existing application container.
3. Remove the previous container.
4. Deploy a new container using the updated Docker image.

Verify the running container:

```bash
docker ps
```

Test the application locally:

```bash
curl http://localhost:8080
```

## Phase 5 — GitHub Webhook Integration & Pipeline Automation

Initially, both CI and CD pipelines were executed manually using Jenkins to verify that the individual pipeline stages worked correctly.

After successful manual testing, GitHub Webhook integration was configured to automate the CI pipeline.

### GitHub Webhook Configuration

A webhook was added to the GitHub repository to notify Jenkins whenever code is pushed to the `main` branch.

**Webhook Configuration:**

- Payload URL: `http://<jenkins-server-ip>:8080/github-webhook/`
- Content Type: `application/json`
- Event: Just the push event
- Active: Enabled

### Jenkins Configuration

- GitHub plugin installed.
- GitHub hook trigger for GITScm polling enabled in the CI job.
- `githubPush()` configured in the CI Jenkinsfile.
- Pipeline definitions managed through Pipeline script from SCM.

### Automated Workflow

1. Developer makes changes to the application.
2. Changes are committed and pushed to GitHub.
3. GitHub Webhook sends a notification to Jenkins.
4. Jenkins automatically starts the CI pipeline.
5. CI executes its validation and Docker image build stages.
6. After all CI stages succeed, the CI pipeline automatically triggers the CD job.
7. CD deploys the updated Docker image by replacing the existing application container.
8. The updated application becomes accessible through the browser.

This removes the need to manually trigger the CI and CD jobs for each application update.

## Phase 6 — End-to-End Testing (V1 to V2)

To verify the complete automated CI/CD workflow, the application was updated from V1 to V2.

**Steps Performed:**

1. Modified the application source code from V1 to V2.
2. Committed and pushed the changes to GitHub.
3. GitHub Webhook automatically triggered the Jenkins CI pipeline.
4. CI validated the environment and built the updated Docker image.
5. CI automatically triggered the CD pipeline after successful completion.
6. CD stopped and removed the existing container.
7. CD deployed the updated application container.
8. Refreshed the browser and verified that V2 was successfully deployed.

**Result:**

Successfully verified the complete automated CI/CD workflow, from pushing application code to GitHub to deploying the updated application using Jenkins and Docker.

## Important Notes

- Jenkins and Docker run on the same Ubuntu server for this local-image deployment workflow.
- Both CI and CD pipelines use the locally available Docker image.
- Docker Hub integration and image pushing are not included in this project.
- Jenkins must have Docker permissions before executing the pipelines.
- GitHub Webhooks require Jenkins to be reachable from GitHub.
- Jenkins retrieves pipeline definitions using Pipeline script from SCM.
- The CD pipeline is triggered by the CI pipeline after successful completion of all CI stages.

## What I Learned

Through this hands-on project, I gained practical experience with:

- Understanding Continuous Integration and Continuous Deployment.
- Creating and executing Jenkins Declarative Pipelines.
- Writing Jenkinsfiles using Groovy-based pipeline syntax.
- Integrating GitHub with Jenkins.
- Configuring and testing GitHub Webhooks.
- Using Pipeline script from SCM.
- Automating CI pipeline execution after GitHub pushes.
- Triggering CD automatically from the CI pipeline.
- Building Docker images through Jenkins.
- Managing Docker containers through automated pipelines.
- Deploying updated application versions using CI/CD.
- Understanding the end-to-end application deployment workflow.

## Project Status

**Completed** — Successfully implemented and tested an automated CI/CD workflow using GitHub, Jenkins, Docker, and Ubuntu.

The project includes manual pipeline testing, GitHub Webhook integration, automatic CI triggering after GitHub pushes, automatic CD triggering after successful CI execution, and successful application updates from V1 to V2.

---

**Author:** [thealilabs](https://github.com/thealilabs)

**Repository:** [ci-cd-begins](https://github.com/thealilabs/ci-cd-begins)
