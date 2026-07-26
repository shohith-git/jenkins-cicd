pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t jenkins-cicd-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Flask application...'
                bat 'docker run --rm jenkins-cicd-app python -m py_compile app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Docker container...'
                bat '''
                docker stop jenkins-cicd-container
                docker rm jenkins-cicd-container
                docker run -d --name jenkins-cicd-container -p 5000:5000 jenkins-cicd-app
                '''
            }
        }
    }
}