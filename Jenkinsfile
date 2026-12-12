pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t automated-cicd-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop cicd-web-app || true'
                sh 'docker rm cicd-web-app || true'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker run -d --name cicd-web-app -p 8081:80 automated-cicd-app'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081'
            }
        }
    }
}
