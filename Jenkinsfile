
pipeline {
    agent any

    stages {

        stage('Verify Docker') {
            steps {
                sh 'docker --version'
                sh 'docker info'
            }
        }

stage('Inspect Repository') {
    steps {
        sh '''
            echo "Repository folders:"
            ls -la

            echo "Repository files:"
            find . -maxdepth 4 -type f | sort | head -100
        '''
    }
}
        stage('Inspect Dockerfiles') {
            steps {
                sh '''
                    pwd
                    find . -maxdepth 4 -type f -iname "Dockerfile*"
                '''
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
