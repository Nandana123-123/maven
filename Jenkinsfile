
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Maven Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')
                    ]) {
                        bat 'mvn sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=Sonar-jenkins-new -Dsonar.token=%SONAR_TOKEN%'
                    }
                }
            }
        }
    }
}
