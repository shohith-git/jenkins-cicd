# Jenkins CI/CD Pipeline with Docker

## Overview

This project demonstrates a basic Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins** and **Docker**. A simple Flask web application is automatically built, tested, and deployed through a Jenkins pipeline defined in a **Jenkinsfile**.

This project was completed as **Task 2** of the **Elevate Labs DevOps Internship**.

---

## Objectives

- Automate the application build process using Jenkins.
- Validate the application before deployment.
- Deploy the application as a Docker container.
- Understand the fundamentals of CI/CD automation.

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

```text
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

## Features

- Automated CI/CD pipeline using Jenkins
- Docker-based application deployment
- Source code managed with GitHub
- Automatic SCM polling for new commits
- Basic application validation before deployment

---

## Jenkins Pipeline Stages

### Build

- Builds the Docker image for the Flask application.

### Test

- Performs Python syntax validation using:

```bash
python -m py_compile app.py
```

### Deploy

- Stops the existing container (if available).
- Removes the old container.
- Deploys a new Docker container running the latest application.

---

## Docker Commands Used

### Build Docker Image

```bash
docker build -t jenkins-cicd-app .
```

### Run Docker Container

```bash
docker run -d -p 5000:5000 --name jenkins-cicd-container jenkins-cicd-app
```

---

## Jenkins Configuration

- Jenkins installed on Windows
- Pipeline Job
- Pipeline configured using **Pipeline Script from SCM**
- Source Code Management: **Git**
- Repository hosted on **GitHub**
- Branch: `main`
- Jenkinsfile stored in the repository
- Automatic pipeline trigger using **Poll SCM**

---

## Application

The Flask application displays:

```text
Hello from Jenkins CI/CD Pipeline!
```

The application is accessible at:

```text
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

Successfully implemented a CI/CD pipeline using Jenkins and Docker that:

- Retrieves the latest source code from GitHub.
- Builds the Docker image automatically.
- Performs application validation.
- Deploys the application inside a Docker container.
- Supports automatic build execution through Jenkins SCM polling.

This project demonstrates the core concepts of Continuous Integration and Continuous Deployment using Jenkins, Docker, Git, and GitHub.

---

## Author

**Shohith Kumar K**