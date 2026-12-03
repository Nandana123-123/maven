
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
<<<<<<< HEAD
                echo 'GitHub checkout successful'
=======
                checkout scm
>>>>>>> aa579bdb201f67de4a7a93b5c08d5c77b0e60f67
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
<<<<<<< HEAD
                        bat 'mvn sonar:sonar -Dsonar.projectKey=Sonar-jenkins-new -Dsonar.token=%SONAR_TOKEN%'
=======
                        bat 'mvn sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=Sonar-jenkins-new -Dsonar.token=%SONAR_TOKEN%'
>>>>>>> aa579bdb201f67de4a7a93b5c08d5c77b0e60f67
                    }
                }
            }
        }
    }
}
