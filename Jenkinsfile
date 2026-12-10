pipeline {
    agent any

    stages {

        stage('GIT CHECKOUT') {
            steps {
                checkout scm
            }
        }

        stage('MAVEN CLEAN') {
            steps {
                sh './mvnw clean'
            }
        }

        stage('COMPILATION') {
            steps {
                sh './mvnw compile'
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
                        ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                        -Dsonar.projectKey=timesheet-project \
                        -Dsonar.projectName=Timesheet-Project \
                        -Dsonar.login=$SONAR_AUTH_TOKEN
                    '''
                }

                echo 'SONARQUBE DASHBOARD: http://localhost:9000/dashboard?id=timesheet-project'

                script {
                    currentBuild.description =
                        'SonarQube: http://localhost:9000/dashboard?id=timesheet-project'
                }
            }
        }

        stage('QUALITY GATE') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD, TESTS, SONARQUBE AND QUALITY GATE SUCCESSFUL!'
            echo 'SONARQUBE: http://localhost:9000/dashboard?id=timesheet-project'
        }

        failure {
            echo 'PIPELINE FAILED! CHECK THE CONSOLE OUTPUT.'
        }

        always {
            echo 'CI/CD PIPELINE FINISHED.'
        }
    }
}
