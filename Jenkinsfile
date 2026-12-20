
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
        DOCKER = "C:\\Users\\rishu\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'python -m py_compile app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "\"%DOCKER%\" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest ."
            }
        }

        stage('Push Docker Image') {
            steps {
                bat "\"%DOCKER%\" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%"
                bat "\"%DOCKER%\" push %REGISTRY%/%IMAGE_NAME%:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
    }
}
