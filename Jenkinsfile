
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Maven Validation') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube Analysis'

                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
                        echo Checking Maven...
                        where mvn
                        call mvn -version

                        echo Starting SonarQube Scanner...
                        call mvn -B sonar:sonar -Dsonar.projectKey=simple-calculator1 -Dsonar.verbose=true
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube Analysis Successful!'
        }

        failure {
            echo 'Build Failed. Check Console Output.'
        }
    }
}
