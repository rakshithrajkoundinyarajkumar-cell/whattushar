pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Users\\Rakshith raj\\AppData\\Local\\Programs\\Python\\Python311\\python.exe" app.py --test'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"C:\\Users\\Rakshith raj\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"C:\\Users\\Rakshith raj\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} is available in the registry."
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
