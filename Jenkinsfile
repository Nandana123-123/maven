
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'

                git branch: 'main',
                    url: 'https://github.com/Nandana123-123/maven.git'
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Maven project'

                bat 'mvn clean package'
            }
        }

        stage('Build Successful') {
            steps {
                echo 'Maven project built successfully!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
