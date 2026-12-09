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
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }
        failure {
            echo 'BUILD FAILED!'
        }
    }
}
