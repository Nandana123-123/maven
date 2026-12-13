
pipeline {

    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    withSonarQubeEnv('SonarQube-Local') {
                        bat '''
                            mvn sonar:sonar ^
                            -Dsonar.projectKey=jenkin-github-sonarqube ^
                            -Dsonar.projectName=jenkin-github-sonarqube ^
                            -Dsonar.host.url=http://localhost:9000 ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: Maven Build and SonarQube Analysis Completed!'
        }

        failure {
            echo 'FAILED: Please check Jenkins Console Output.'
        }
    }
}
