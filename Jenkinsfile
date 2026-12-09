
pipeline {
    agent any

    environment {
        DOCKER_BUILDKIT = '1'
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Docker') {
            steps {
                sh 'docker --version'
                sh 'docker info'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t tahadevelopers/greenx-backend:${BUILD_NUMBER} ./GreenX_DCS_Assesment_Tool_Backend

                    docker build -t tahadevelopers/greenx-frontend:${BUILD_NUMBER} ./greenX-assessment-tool-frontend
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=GreenX \
                        -Dsonar.projectName=GreenX \
                        -Dsonar.sources=GreenX_DCS_Assesment_Tool_Backend,greenX-assessment-tool-frontend/src \
                        -Dsonar.exclusions=**/node_modules/**,**/build/**,**/__pycache__/**
                    '''
                }
            }
        }


        
stage('Trivy Image Scan') {
    steps {
        sh '''
            echo "Scanning Backend Image..."

            docker run --rm \
                -v /var/run/docker.sock:/var/run/docker.sock \
                -v trivy-cache:/root/.cache/ \
                aquasec/trivy:latest image \
                --severity HIGH,CRITICAL \
                --exit-code 0 \
                tahadevelopers/greenx-backend:${BUILD_NUMBER}

            echo "Scanning Frontend Image..."

            docker run --rm \
                -v /var/run/docker.sock:/var/run/docker.sock \
                -v trivy-cache:/root/.cache/ \
                aquasec/trivy:latest image \
                --severity HIGH,CRITICAL \
                --exit-code 0 \
                tahadevelopers/greenx-frontend:${BUILD_NUMBER}
        '''
    }
}



stage('Docker Push') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhubcred',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            sh '''
                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                docker push tahadevelopers/greenx-backend:${BUILD_NUMBER}

                docker push tahadevelopers/greenx-frontend:${BUILD_NUMBER}

                docker logout
            '''
        }
    }
}


        
stage('Manual Approval') {
    steps {
        timeout(time: 10, unit: 'MINUTES') {
            input(
                message: 'Do you approve GreenX deployment?',
                ok: 'Approve Deployment',
                submitter: 'taha'
            )
        }
    }
}


     stage('Deploy') {
    steps {
        sh '''
            echo "Deploying GreenX Backend..."
            docker service update \
                --with-registry-auth \
                --image tahadevelopers/greenx-backend:${BUILD_NUMBER} \
                greenx_backend

            echo "Deploying GreenX Frontend..."
            docker service update \
                --with-registry-auth \
                --image tahadevelopers/greenx-frontend:${BUILD_NUMBER} \
                greenx_frontend
        '''
    }
}   



        post {
    success {
        emailext(
            subject: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}",
            body: """
                <h3>GreenX Pipeline Successful</h3>
                <p>Build: ${BUILD_NUMBER}</p>
                <p>Status: SUCCESS</p>
                <p>Build URL: ${BUILD_URL}</p>
            """,
            to: 'YOUR_EMAIL@gmail.com'
        )
    }

    failure {
        emailext(
            subject: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}",
            body: """
                <h3>GreenX Pipeline Failed</h3>
                <p>Build: ${BUILD_NUMBER}</p>
                <p>Status: FAILURE</p>
                <p>Build URL: ${BUILD_URL}</p>
            """,
            to: 'YOUR_EMAIL@gmail.com'
        )
    }
}
    }
}
