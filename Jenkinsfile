pipeline {
    agent any

    environment {
        IMAGE_NAME = "ullascr7/jenkins-java-app"
        DOCKERHUB_CREDS = "dockerhub-credentials"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ullascr7/sonar1.git'
            }
        }

        stage('Build Application') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh "docker build -t \"${IMAGE_NAME}:${env.BUILD_NUMBER}\" ."
                    } else {
                        bat "docker build -t \"${IMAGE_NAME}:${env.BUILD_NUMBER}\" ."
                    }
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDS}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                        docker push %IMAGE_NAME%:%BUILD_NUMBER%
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline executed successfully! Image pushed: ${IMAGE_NAME}:${env.BUILD_NUMBER}"
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
