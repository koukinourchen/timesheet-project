pipeline {
    agent any

    stages {

        stage('GIT CHECKOUT') {
            steps {
                checkout scm
            }
        }

        stage('COMPILATION') {
            steps {
                sh './mvnw clean compile'
            }
        }

        stage('UNIT TESTS') {
            steps {
                sh './mvnw test'
            }
        }

        stage('PACKAGE') {
            steps {
                sh './mvnw package -DskipTests'
            }
        }

        stage('SONARQUBE ANALYSIS') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        ./mvnw sonar:sonar \
                        -Dsonar.projectKey=timesheet-project \
                        -Dsonar.projectName=Timesheet-Project \
                        -Dsonar.token=$SONAR_AUTH_TOKEN
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD, TESTS AND SONARQUBE ANALYSIS SUCCESSFUL!'
        }

        failure {
            echo 'PIPELINE FAILED! CHECK THE CONSOLE OUTPUT.'
        }

        always {
            echo 'CI/CD PIPELINE FINISHED.'
        }
    }
}
