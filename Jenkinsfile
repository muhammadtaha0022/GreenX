pipeline {
    agent any

    environment {
        // Credentials
        DOCKERHUB_CREDENTIALS = credentials('dockerhubcred')
        SONAR_TOKEN = credentials('sonarqube-token')

        // Docker Images
        BACKEND_IMAGE = 'tahadevelopers/greenx-backend'
        FRONTEND_IMAGE = 'tahadevelopers/greenx-frontend'

        // SonarQube
        SCANNER_HOME = tool 'sonar-scanner'
        SONAR_HOST_URL = 'http://54.234.134.239:9000'
        SONAR_PROJECT_KEY = 'GreenX'

        // Reports
        TRIVY_TEMPLATE_HOST = '/opt/trivy-templates'
        JENKINS_WORKSPACE_HOST = '/var/lib/docker/volumes/jenkins_home/_data/workspace/GreenX-CI'

        // Email
        EMAIL_TO = 'itfati07@gmail.com'

        DOCKER_BUILDKIT = '1'
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Verify Docker
        stage('Verify Docker') {
            steps {
                sh '''
                    docker --version
                    docker info
                '''
            }
        }

        // 3. SonarQube Analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                        -Dsonar.projectName=GreenX \
                        -Dsonar.sources=GreenX_DCS_Assesment_Tool_Backend,greenX-assessment-tool-frontend/src \
                        -Dsonar.exclusions=**/node_modules/**,**/build/**,**/__pycache__/**
                    '''
                }
            }
        }



stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
        
        // 4. Docker Build
        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t $BACKEND_IMAGE:$BUILD_NUMBER ./GreenX_DCS_Assesment_Tool_Backend

                    docker build -t $FRONTEND_IMAGE:$BUILD_NUMBER ./greenX-assessment-tool-frontend
                '''
            }
        }

        // 5. Trivy Image Scan
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        -v "$TRIVY_TEMPLATE_HOST:/templates:ro" \
                        -v "$JENKINS_WORKSPACE_HOST:/reports" \
                        aquasec/trivy:latest image \
                        --format template \
                        --template "@/templates/html.tpl" \
                        --output /reports/trivy-backend.html \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        $BACKEND_IMAGE:$BUILD_NUMBER

                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        -v "$TRIVY_TEMPLATE_HOST:/templates:ro" \
                        -v "$JENKINS_WORKSPACE_HOST:/reports" \
                        aquasec/trivy:latest image \
                        --format template \
                        --template "@/templates/html.tpl" \
                        --output /reports/trivy-frontend.html \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        $FRONTEND_IMAGE:$BUILD_NUMBER
                '''
            }
        }

        // 6. SonarQube HTML Report
        stage('SonarQube HTML Report') {
            steps {
                sh '''
                    curl --fail --silent --show-error \
                        -u "$SONAR_TOKEN:" \
                        --get "$SONAR_HOST_URL/api/measures/component" \
                        --data-urlencode "component=$SONAR_PROJECT_KEY" \
                        --data-urlencode "metricKeys=bugs,vulnerabilities,code_smells,coverage,duplicated_lines_density,ncloc" \
                        -o sonar-report.json

                    python3 - <<'PY'
import json
from html import escape

data = json.load(open("sonar-report.json"))

measures = {
    item["metric"]: item.get("value", "N/A")
    for item in data["component"]["measures"]
}

labels = {
    "bugs": "Bugs",
    "vulnerabilities": "Vulnerabilities",
    "code_smells": "Code Smells",
    "coverage": "Code Coverage (%)",
    "duplicated_lines_density": "Duplicated Lines (%)",
    "ncloc": "Lines of Code"
}

rows = "".join(
    f"<tr><td>{label}</td><td>{escape(str(measures.get(key, 'N/A')))}</td></tr>"
    for key, label in labels.items()
)

report = f"""<!DOCTYPE html>
<html>
<head>
<title>GreenX SonarQube Report</title>
<style>
body {{font-family:Arial;margin:40px;background:#f4f6f8}}
table {{border-collapse:collapse;width:100%;background:white}}
th,td {{padding:14px;border:1px solid #ddd;text-align:left}}
th {{background:#243447;color:white}}
</style>
</head>
<body>
<h1>GreenX SonarQube Analysis Report</h1>
<table>
<tr><th>Metric</th><th>Value</th></tr>
{rows}
</table>
</body>
</html>"""

with open("sonarqube-report.html", "w") as file:
    file.write(report)
PY
                '''
            }
        }

        // 7. Docker Push
        stage('Docker Push') {
            steps {
                sh '''
                    set +x

                    trap 'docker logout >/dev/null 2>&1 || true' EXIT

                    echo "$DOCKERHUB_CREDENTIALS_PSW" | \
                    docker login \
                        -u "$DOCKERHUB_CREDENTIALS_USR" \
                        --password-stdin

                    docker push $BACKEND_IMAGE:$BUILD_NUMBER

                    docker push $FRONTEND_IMAGE:$BUILD_NUMBER
                '''
            }
        }

        // 8. Manual Approval
stage('Manual Approval') {
    steps {
        timeout(time: 10, unit: 'MINUTES') {
            input(
                message: "Approve deployment of tag: ${params.DEPLOY_TAG}?",
                ok: 'Approve Deployment',
                submitter: 'taha'
            )
        }
    }
}
        // 9. Deploy
      stage('Deploy') {
    steps {
        script {
            if (!params.DEPLOY_TAG?.trim()) {
                error('Deployment tag cannot be empty')
            }
        }

        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhubcred',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            sh '''
                set +x

                echo "$DOCKER_PASS" | docker login \
                    -u "$DOCKER_USER" \
                    --password-stdin

                docker pull tahadevelopers/greenx-backend:${DEPLOY_TAG}
                docker pull tahadevelopers/greenx-frontend:${DEPLOY_TAG}

                docker service update \
                    --with-registry-auth \
                    --image tahadevelopers/greenx-backend:${DEPLOY_TAG} \
                    greenx_backend

                docker service update \
                    --with-registry-auth \
                    --image tahadevelopers/greenx-frontend:${DEPLOY_TAG} \
                    greenx_frontend

                docker logout
            '''
        }
    }
}
    }

    // 10. Post Actions
    post {

        success {
            emailext(
                subject: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}",
                body: """
                    <h2>GreenX Pipeline Successful!</h2>
                    <p>Project: GreenX</p>
                    <p>Build Number: ${BUILD_NUMBER}</p>
                    <p>Status: SUCCESS</p>
                    <p>Security Scans: Completed</p>
                    <p>Deployment: Successful</p>
                    <p>SonarQube and Trivy HTML reports are attached.</p>
                    <p>Build URL: ${BUILD_URL}</p>
                """,
                to: "${EMAIL_TO}",
                mimeType: 'text/html',
                attachmentsPattern: 'sonarqube-report.html,trivy-backend.html,trivy-frontend.html'
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}",
                body: """
                    <h2>GreenX Pipeline Failed!</h2>
                    <p>Build Number: ${BUILD_NUMBER}</p>
                    <p>Status: FAILURE</p>
                    <p>Build URL: ${BUILD_URL}</p>
                """,
                to: "${EMAIL_TO}",
                mimeType: 'text/html'
            )
        }
    }
}
