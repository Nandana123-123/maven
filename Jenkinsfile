
pipeline {
    agent any

    // Maven configuration from Jenkins Tools
    tools {
        maven 'Maven3'
    }

    environment {
        DOCKER_IMAGE = "nandanaa123/jenkin-docker"
        IMAGE_TAG = "build-${BUILD_NUMBER}"

        PATH = "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {

        // Stage 1: Checkout code from GitHub
        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub...'
                git branch: 'main',
                    url: 'https://github.com/Nandana123-123/maven.git'
            }
        }

        // Stage 2: Build Java application
        stage('Application Build') {
            steps {
                echo 'Building Java application...'
                bat 'mvn clean package'
            }
        }

        // Stage 3: Verify Docker connection
        stage('Docker Verification') {
            steps {
                echo 'Checking Docker installation...'
                bat 'docker --version'
                bat 'docker info'
            }
        }

        // Stage 4: Build Docker image
        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
            }
        }

        // Stage 5: Tag Docker image
        stage('Docker Image Tagging') {
            steps {
                echo 'Tagging Docker image...'
                bat 'docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest'
            }
        }

        // Stage 6: Push image to Docker Hub
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin

                        docker push %DOCKER_IMAGE%:%IMAGE_TAG%

                        docker push %DOCKER_IMAGE%:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output for errors.'
        }

        always {
            echo 'Docker pipeline execution completed.'
        }
    }
}
