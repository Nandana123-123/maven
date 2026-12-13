
pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        DOCKER_IMAGE = "nandanaa123/jenkin-docker"
        IMAGE_TAG = "build-${BUILD_NUMBER}"

        PATH = "C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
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

        // Stage 2: Maven Build and Testing
        stage('Maven Build and Test') {
            steps {
                echo 'Building Java application using Maven...'

                bat 'mvn clean package'
            }
        }

        // Stage 3: Build Docker Image
        stage('Docker Image Build') {
            steps {
                echo 'Creating Docker image...'

                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
            }
        }

        // Stage 4: Tag Docker Image
        stage('Docker Image Tagging') {
            steps {
                echo 'Tagging Docker image...'

                bat 'docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest'
            }
        }

        // Stage 5: Push Image to Docker Hub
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
            echo 'SUCCESS: Application built and Docker image pushed successfully!'
        }

        failure {
            echo 'FAILED: Please check Jenkins Console Output.'
        }

        always {
            echo 'DevOps CI Pipeline execution completed.'
        }
    }
}
