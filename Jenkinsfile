pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ullascr7/sonar1.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean install'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
                    mvn sonar:sonar ^
                    -Dsonar.projectKey=Jenkins-Calculator
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build Successful!'
        }
        failure {
            echo 'Build Failed. Check Console Output.'
        }
    }
}
