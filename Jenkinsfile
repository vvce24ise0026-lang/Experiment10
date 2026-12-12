
pipeline {
    agent any

    environment {
        IMAGE_NAME = "localhost:5000/abh-app"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Source code checked out from GitHub'
                bat 'dir'
            }
        }

        stage('Application Build & Test') {
            steps {
                echo 'Checking application files'
                bat 'if not exist app.py exit /b 1'
                bat 'if not exist Dockerfile exit /b 1'
                echo 'Application files verified successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker --version'
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Push Image to Registry') {
            steps {
                bat 'docker push %IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
