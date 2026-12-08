
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    parameters {
        string(
            name: 'DEPLOY_TAG',
            defaultValue: '',
            description: 'Enter Docker image tag. Leave empty for current build.'
        )
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_BUILDKIT = '1'

        NVD_API_KEY = credentials('nvd-api-key')
        DOCKERHUB = credentials('dockerhubcred')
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
                    docker build \
                    -t tahadevelopers/greenx-backend:${BUILD_NUMBER} \
                    ./GreenX_DCS_Assesment_Tool_Backend

                    docker build \
                    -t tahadevelopers/greenx-frontend:${BUILD_NUMBER} \
                    ./greenX-assessment-tool-frontend
                '''
            }
        }

        stage('Parallel Security Analysis') {
            parallel {

                stage('SonarQube Analysis') {
                    steps {
                        withSonarQubeEnv('SonarQube') {
                            sh """
                                ${SCANNER_HOME}/bin/sonar-scanner \
                                -Dsonar.projectKey=GreenX \
                                -Dsonar.projectName=GreenX \
                                -Dsonar.sources=GreenX_DCS_Assesment_Tool_Backend,greenX-assessment-tool-frontend/src \
                                -Dsonar.exclusions=**/node_modules/**,**/build/**,**/__pycache__/**,dependency-check-report/**,trivy-*.html
                            """
                        }
                    }
                }

                stage('OWASP Dependency Check') {
                    steps {
                        sh 'mkdir -p dependency-check-report'

                        dependencyCheck(
                            additionalArguments: "--scan ./ --format HTML --format XML --out dependency-check-report --nvdApiKey ${NVD_API_KEY}",
                            odcInstallation: 'dp'
                        )

                        dependencyCheckPublisher(
                            pattern: 'dependency-check-report/dependency-check-report.xml'
                        )
                    }
                }
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    wget -q https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/html.tpl -O trivy-html.tpl

                    trivy image \
                    --severity HIGH,CRITICAL \
                    --format template \
                    --template "@trivy-html.tpl" \
                    --output trivy-backend-report.html \
                    tahadevelopers/greenx-backend:${BUILD_NUMBER}

                    trivy image \
                    --severity HIGH,CRITICAL \
                    --format template \
                    --template "@trivy-html.tpl" \
                    --output trivy-frontend-report.html \
                    tahadevelopers/greenx-frontend:${BUILD_NUMBER}
                '''
            }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKERHUB_PSW" | docker login \
                    -u "$DOCKERHUB_USR" --password-stdin

                    docker push tahadevelopers/greenx-backend:${BUILD_NUMBER}

                    docker push tahadevelopers/greenx-frontend:${BUILD_NUMBER}
                '''
            }
        }

        stage('Approval') {
            steps {
                input message: 'Do you approve GreenX deployment?',
                      ok: 'Approve'
            }
        }

        stage('Deploy') {
            steps {
                script {
                    def deployTag = params.DEPLOY_TAG?.trim() ?: env.BUILD_NUMBER

                    if (!(deployTag ==~ /^[a-zA-Z0-9_.-]+$/)) {
                        error("Invalid Docker image tag: ${deployTag}")
                    }

                    echo "Deploying GreenX image tag: ${deployTag}"

                    sh """
                        docker service update \
                        --with-registry-auth \
                        --image tahadevelopers/greenx-backend:${deployTag} \
                        greenx_backend

                        docker service update \
                        --with-registry-auth \
                        --image tahadevelopers/greenx-frontend:${deployTag} \
                        greenx_frontend
                    """
                }
            }
        }
    }

    post {

        success {
            emailext(
                subject: "SUCCESS: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                    <h2>GreenX Pipeline Successful!</h2>
                    <p>Project: ${JOB_NAME}</p>
                    <p>Build: ${BUILD_NUMBER}</p>
                    <p>Status: SUCCESS</p>
                    <p>Security Scans: Completed</p>
                    <p>Deployment: Successful</p>
                """,
                to: 'itfati07@gmail.com',
                mimeType: 'text/html',
                attachmentsPattern: 'dependency-check-report/dependency-check-report.html,trivy-backend-report.html,trivy-frontend-report.html',
                attachLog: true
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                    <h2>GreenX Pipeline Failed!</h2>
                    <p>Project: ${JOB_NAME}</p>
                    <p>Build: ${BUILD_NUMBER}</p>
                    <p>Status: FAILURE</p>
                    <p>Build URL: ${BUILD_URL}</p>
                """,
                to: 'itfati07@gmail.com',
                mimeType: 'text/html'
            )
        }

        always {
            sh 'docker logout || true'
        }
    }
}
