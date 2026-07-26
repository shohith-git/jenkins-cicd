# Jenkins CI/CD Pipeline with Docker

## Overview

This project demonstrates a basic Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins** and **Docker**. A simple Flask web application is automatically built, tested, and deployed through a Jenkins pipeline defined in a `Jenkinsfile`.

This project was completed as **Task 2** of the **Elevate Labs DevOps Internship**.

---

## Objectives

- Automate the application build process using Jenkins.
- Perform a basic application validation step.
- Deploy the application as a Docker container.
- Understand the fundamentals of CI/CD pipelines.

---

## Technologies Used

- Jenkins
- Docker
- Python 3
- Flask
- Git
- GitHub

---

## Project Structure

```
Jenkins-CICD/
│
├── screenshots/
│   ├── 01-jenkins-dashboard.png
│   ├── 02-successful-build.png
│   ├── 03-console-output.png
│   └── 04-running-application.png
│
├── app.py
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
└── README.md
```

---

## Jenkins Pipeline Stages

### Build
- Builds the Docker image for the Flask application.

### Test
- Performs a Python syntax validation using:

```bash
python -m py_compile app.py
```

### Deploy
- Stops any existing container.
- Removes the old container.
- Starts a new Docker container running the application.

---

## Docker Commands Used

### Build Image

```bash
docker build -t jenkins-cicd-app .
```

### Run Container

```bash
docker run -d -p 5000:5000 --name jenkins-cicd-container jenkins-cicd-app
```

---

## Jenkins Configuration

- Jenkins installed on Windows
- Pipeline Job
- Pipeline configured using **Pipeline Script from SCM**
- Source Code Management: Git
- Repository: GitHub
- Branch: `main`
- Jenkinsfile stored in the repository

---

## Application

The Flask application displays:

```
Hello from Jenkins CI/CD Pipeline!
```

The application is accessible at:

```
http://localhost:5000
```

---

## Screenshots

### Jenkins Dashboard

![Jenkins Dashboard](screenshots/01-jenkins-dashboard.png)

---

### Successful Jenkins Build

![Successful Jenkins Build](screenshots/02-successful-build.png)

---

### Jenkins Console Output

![Jenkins Console Output](screenshots/03-console-output.png)

---

### Running Flask Application

![Running Flask Application](screenshots/04-running-application.png)

---

## Outcome

Successfully implemented a Jenkins CI/CD pipeline that automatically:

- Retrieves source code from GitHub
- Builds a Docker image
- Validates the application
- Deploys the application inside a Docker container

This project demonstrates the fundamentals of CI/CD automation using Jenkins and Docker.

---

## Repository

GitHub Repository:

**https://github.com/shohith-git/jenkins-cicd**

---

## Author

**Shohith Kumar K**