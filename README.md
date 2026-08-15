# CI/CD Pipeline Automation System

## 📌 Project Overview

This project demonstrates an automated CI/CD pipeline using Jenkins, Docker, GitHub, and Docker Hub.

The pipeline automatically:

1. Gets source code from GitHub
2. Builds the application
3. Tests the application
4. Builds a Docker image
5. Pushes the Docker image to Docker Hub
6. Deploys the application using Docker

---

## 🛠️ Technologies Used

- Git & GitHub
- Jenkins
- Docker
- Docker Hub
- HTML
- CSS
- Nginx

---

## 📂 Project Structure

```text
Project-2-CICD-Pipeline/
│
├── app/
│   ├── index.html
│   └── style.css
│
├── docker/
│   └── Dockerfile
│
├── jenkins/
│   └── Jenkinsfile
│
├── screenshots/
│   ├── 01-project-structure.png
│   ├── 02-application-running.png
│   ├── 03-docker-container.png
│   ├── 04-dockerhub.png
│   ├── 05-github.png
│   ├── 06-jenkins-configuration.png
│   ├── 13-jenkins-dockerhub-push.png
│   ├── 14-jenkins-pipeline-success.png
│   └── 15-final-docker-deployment.png
│
└── README.md
```

---

## 🔄 CI/CD Pipeline Workflow

```text
Developer
    ↓
GitHub
    ↓
Jenkins
    ↓
Build
    ↓
Test
    ↓
Docker Build
    ↓
Docker Hub
    ↓
Docker Deploy
    ↓
Application Running
```

---

## 🐳 Docker

The application is packaged into a Docker image using the Dockerfile.

### Build Docker Image

```bash
docker build -f docker/Dockerfile -t akanksha2104/cicd-web-app:latest .
```

### Run Docker Container

```bash
docker run -d -p 8081:80 --name cicd-web-container akanksha2104/cicd-web-app:latest
```

The application can then be accessed at:

```text
http://localhost:8081
```

---

## ⚙️ Jenkins Pipeline

The Jenkins pipeline is defined in:

```text
jenkins/Jenkinsfile
```

The pipeline contains the following stages:

- Build
- Test
- Docker Build
- Docker Push
- Deploy

Jenkins automatically retrieves the project from GitHub and executes the pipeline.

---

## 🐳 Docker Hub

Docker image:

```text
akanksha2104/cicd-web-app:latest
```

The Docker image is pushed to Docker Hub automatically by Jenkins.

---

## 📸 Screenshots

### Project Structure

![Project Structure](screenshots/01-project-structure.png)

### Application Running

![ local website running](screenshots/02-website-local.png)

### Docker Container

![Docker Container](screenshots/04-docker-container-running.png)

### Docker Hub

![Docker Hub](screenshots/06-dockerhub-repository.png)

### GitHub Repository

![GitHub Repository](screenshots/08-github-repository.png)

### Jenkins Configuration

![Jenkins Configuration](screenshots/10-jenkins-configuration.png)

### Jenkins Docker Hub Push

![Docker Hub Push](screenshots/13-jenkins-dockerhub-push.png)

### Jenkins Pipeline Success

![Jenkins Pipeline Success](screenshots/14-final-cicd-pipeline-success.png)

### Final Docker Deployment

![Final Deployment](screenshots/15-final-docker-deployment.png)

---

## ✅ Final Result

The CI/CD pipeline successfully automates the process from source code to deployment.

```text
GitHub → Jenkins → Build → Test → Docker Build → Docker Hub → Deploy
```

**Pipeline Status: SUCCESS ✅**

---

## 👩‍💻 Author

**Akanksha Patil**

BCA Graduate | Cloud Computing & DevOps Intern