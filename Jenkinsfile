
pipeline {
    agent any

    stages {

        stage('Verify Docker') {
            steps {
                sh 'docker --version'
                sh 'docker info'
            }
        }

        stage('Build Backend') {
            steps {
                sh '''
                    docker build \
                    -t greenx-backend:latest \
                    ./GreenX_DCS_Assesment_Tool_Backend
                '''
            }
        }

        stage('Build Frontend') {
            steps {
                sh '''
                    docker build \
                    -t greenx-frontend:latest \
                    ./greenX-assessment-tool-frontend
                '''
            }
        }
    }
}
