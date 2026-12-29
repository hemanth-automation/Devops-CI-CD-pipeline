# Java Maven CI/CD Automation Using Jenkins, Docker & GitHub

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Delivery (CI/CD) pipeline using Jenkins, Maven, Docker, and GitHub.

Whenever new code is pushed to the GitHub repository, a webhook automatically triggers the Jenkins pipeline. Jenkins builds the Java application using Maven, creates a Docker image, and runs the application inside a Docker container.

## Architecture

```text
Developer
    |
    | Git Push
    v
GitHub Repository
    |
    | GitHub Webhook
    v
ngrok HTTPS Tunnel
    |
    v
Jenkins CI/CD Pipeline
    |
    | Clone Repository
    v
Maven Build
    |
    | Generate JAR
    v
Docker Image Build
    |
    v
Docker Container Run
    |
    v
Application Output
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Application development |
| Apache Maven | Build automation |
| Git & GitHub | Source code management |
| Docker | Application containerization |
| Jenkins | CI/CD automation |
| ngrok | Public HTTPS tunnel for webhook |
| Visual Studio Code | Development environment |
| Windows 11 | Operating system |

## Project Structure

```text
Devops-CI-CD-pipeline/
│
├── simple-app/
│   ├── src/
│   │   ├── main/
│   │   │   └── java/
│   │   │       └── com/example/
│   │   │           └── App.java
│   │   └── test/
│   │       └── java/
│   │           └── com/example/
│   │               └── AppTest.java
│   │
│   ├── pom.xml
│   └── Dockerfile
│
├── Jenkinsfile
├── README.md
└── screenshots/
```

## CI/CD Pipeline Stages

1. **Clone Git Repository** – Jenkins retrieves the latest source code from GitHub.
2. **Maven Build** – Maven compiles and packages the Java application.
3. **Docker Image Build** – Docker creates an image containing the Java application.
4. **Docker Container Run** – The application runs inside a Docker container.
5. **Automatic Trigger** – GitHub webhook triggers Jenkins whenever code is pushed.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/hemanth-automation/Devops-CI-CD-pipeline.git
```

### 2. Navigate to the application directory

```bash
cd Devops-CI-CD-pipeline/simple-app
```

### 3. Build using Maven

```bash
mvn clean package
```

### 4. Build Docker image

```bash
docker build -t simple-app:latest .
```

### 5. Run Docker container

```bash
docker run --name cicd-app-container simple-app:latest
```

## GitHub Webhook Integration

GitHub webhook integration is configured to notify Jenkins whenever new code is pushed to the repository.

ngrok provides a public HTTPS endpoint that forwards webhook requests to the locally running Jenkins server.

This enables automatic pipeline execution without manually clicking Build Now.

## Screenshots

Project screenshots are available in the `screenshots/` directory.

- GitHub Repository Setup
- Maven Build Success
- Docker Image and Container
- Jenkins Pipeline Execution
- GitHub Webhook and ngrok Integration

## Project Outcome

Successfully implemented an automated CI/CD workflow integrating GitHub, Jenkins, Maven, Docker, and ngrok.

The project demonstrates source code management, automated builds, Docker containerization, and webhook-based pipeline triggering.

## Author

**Hemanth Kumar**

GitHub: [hemanth-automation](https://github.com/hemanth-automation)

---

⭐ If you find this project useful, feel free to explore the repository!
## 📸 Project Screenshots

### 1. GitHub Repository

![GitHub Profile](screenshots/01-GitHub/01-github-profile.png)

![Repository Structure](screenshots/01-GitHub/02-repository-structure.png)

![README Page](screenshots/01-GitHub/03-readme-page.png)

![Commit History](screenshots/01-GitHub/04-commit-history.png)

### 2. Maven Build

![Maven Project Structure](screenshots/02-Maven/05-maven-project-structure.png)

![POM XML](screenshots/02-Maven/06-pom-xml.png)

![Maven Build Success](screenshots/02-Maven/07-maven-build-success.png)

### 3. Docker Containerization

![Dockerfile](screenshots/03-Docker/08-dockerfile.png)

![Docker Image Build](screenshots/03-Docker/09-docker-image-build.png)

![Running Container](screenshots/03-Docker/10-running-container.png)

### 4. Jenkins CI/CD Pipeline

![Jenkins Dashboard](screenshots/04-Jenkins/11-jenkins-dashboard.png)

![Jenkins Configuration](screenshots/04-Jenkins/12-jenkins-configuration.png)

![Pipeline Stage View](screenshots/04-Jenkins/13-pipeline-stage-view.png)

![Console Output Success](screenshots/04-Jenkins/14-console-output-success.png)

### 5. GitHub Webhook Integration with ngrok

![ngrok Forwarding](screenshots/05-GitHub-Webhook-ngrok/15-ngrok-forwarding.png)

![GitHub Webhook HTTP 200](screenshots/05-GitHub-Webhook-ngrok/16-github-webhook-http-200.png)