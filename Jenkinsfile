pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'ruchakundle/e-waste-app'   // replace with your Docker Hub username
        REGISTRY_CREDENTIALS = 'dockerhub-credentials-id'
    }
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/ruchakundle/e-waste-cicd.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${env.BUILD_NUMBER}")
                }
            }
        }
        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', "${REGISTRY_CREDENTIALS}") {
                        docker.image("${DOCKER_IMAGE}:${env.BUILD_NUMBER}").push()
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploy stage - add deployment commands here'
            }
        }
    }
}
