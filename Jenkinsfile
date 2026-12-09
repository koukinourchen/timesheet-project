pipeline {
    agent any

    stages {
        stage('GIT') {
            steps {
                checkout scm
            }
        }

        stage('COMPILATION') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('TEST') {
            steps {
                sh 'mvn test'
            }
        }
    }

    post {
        success {
            echo 'BUILD AND TESTS SUCCESSFUL!'
        }
        failure {
            echo 'BUILD OR TESTS FAILED!'
        }
    }
}
