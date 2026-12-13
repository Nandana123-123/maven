
pipeline {
    agent any

    // Configure Maven from Jenkins Tools
    tools {
        maven 'Maven3'
    }

    // Trigger automatically when GitHub receives a push
    triggers {
        githubPush()
    }

    stages {

        // Stage 1: Checkout GitHub repository
        stage('GitHub Checkout') {
            steps {
                echo 'Fetching source code from GitHub...'

                git branch: 'main',
                    url: 'https://github.com/Nandana123-123/maven.git'
            }
        }

        // Stage 2: Check Maven installation
        stage('Maven Version') {
            steps {
                echo 'Checking Maven version...'

                bat 'mvn -version'
            }
        }

        // Stage 3: Build Maven project
        stage('Maven Build') {
            steps {
                echo 'Cleaning and building project...'

                bat 'mvn clean package'
            }
        }

        // Stage 4: Verify build output
        stage('Build Verification') {
            steps {
                echo 'Maven build completed!'

                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Maven project built successfully!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
