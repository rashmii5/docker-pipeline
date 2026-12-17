
pipeline {
    agent any

    environment {
        REGISTRY = 'localhost:5000'
        IMAGE_NAME = 'student-demo-app'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Application Build & Test') {
            steps {
                echo 'Verifying Python syntax...'
                bat '"C:\\Users\\nayak\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m py_compile app.py'
            }
        }

        stage('Push Image to Registry') {
    steps {
        echo 'Pushing versioned and latest tags...'
        bat '"C:\\Users\\nayak\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}'
        bat '"C:\\Users\\nayak\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push ${REGISTRY}/${IMAGE_NAME}:latest'
    }
}

        stage('Push Image to Registry') {
            steps {
                echo 'Pushing versioned and latest tags...'
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image is available locally and in the registry."
        }
    }
}
