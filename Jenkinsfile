
pipeline {
    agent any

    parameters {
        string(
            name: 'DEPLOY_TAG',
            defaultValue: '',
            description: 'Enter the Docker image tag to deploy, e.g. Jenkins BUILD_NUMBER'
        )
    }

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

        // Trivy HTML Template
        TRIVY_TEMPLATE_HOST = '/opt/trivy-templates'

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

        // 4. Quality Gate
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 5. Docker Build
        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t $BACKEND_IMAGE:$BUILD_NUMBER ./GreenX_DCS_Assesment_Tool_Backend

                    docker build -t $FRONTEND_IMAGE:$BUILD_NUMBER ./greenX-assessment-tool-frontend
                '''
            }
        }

        // 6. Trivy Image Scan
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    mkdir -p reports

                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        -v "$TRIVY_TEMPLATE_HOST:/templates:ro" \
                        -v "$WORKSPACE:/reports" \
                        aquasec/trivy:latest image \
                        --format template \
                        --template "@/templates/html.tpl" \
                        --output /reports/reports/trivy-backend.html \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        $BACKEND_IMAGE:$BUILD_NUMBER

                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        -v "$TRIVY_TEMPLATE_HOST:/templates:ro" \
                        -v "$WORKSPACE:/reports" \
                        aquasec/trivy:latest image \
                        --format template \
                        --template "@/templates/html.tpl" \
                        --output /reports/reports/trivy-frontend.html \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        $FRONTEND_IMAGE:$BUILD_NUMBER
                '''
            }
        }

        // 7. SonarQube HTML Report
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
body {{font-family:Arial;margin:40px;background:#f4f6f8;color:#243447}}
table {{border-collapse:collapse;width:100%;background:white}}
th,td {{padding:14px;border:1px solid #ddd;text-align:left}}
th {{background:#243447;color:white}}
tr:nth-child(even) {{background:#f1f5f9}}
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

        // 8. Docker Push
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

        // 9. Manual Approval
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

        // 10. Deploy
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

    // 11. Post Actions
    post {

        // Save all reports as Jenkins build artifacts
        always {
            archiveArtifacts(
                artifacts: 'sonarqube-report.html,reports/trivy-backend.html,reports/trivy-frontend.html',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }

        success {
            emailext(
                subject: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}",

                body: """
                <html>
                <body style="font-family:Arial,sans-serif;background:#f4f6f8;padding:20px;color:#243447;">

                    <div style="max-width:700px;margin:auto;background:white;padding:25px;border-radius:8px;">

                        <h2 style="color:#16845b;">GreenX Pipeline Successful!</h2>

                        <p>Your GreenX CI/CD pipeline has completed successfully.</p>

                        <table style="width:100%;border-collapse:collapse;margin:20px 0;">
                            <tr style="background:#243447;color:white;">
                                <th style="padding:12px;text-align:left;">Details</th>
                                <th style="padding:12px;text-align:left;">Result</th>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Project</td>
                                <td style="padding:12px;border:1px solid #ddd;">GreenX</td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Build Number</td>
                                <td style="padding:12px;border:1px solid #ddd;">#${BUILD_NUMBER}</td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">SonarQube Quality Gate</td>
                                <td style="padding:12px;border:1px solid #ddd;color:#16845b;">PASSED</td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Trivy Image Scan</td>
                                <td style="padding:12px;border:1px solid #ddd;color:#16845b;">COMPLETED</td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Docker Push</td>
                                <td style="padding:12px;border:1px solid #ddd;color:#16845b;">SUCCESS</td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Deployment</td>
                                <td style="padding:12px;border:1px solid #ddd;color:#16845b;">SUCCESS</td>
                            </tr>
                        </table>

                        <h3 style="color:#243447;">Security & Quality Reports</h3>

                        <table style="width:100%;border-collapse:collapse;">
                            <tr style="background:#e8eef5;">
                                <th style="padding:12px;text-align:left;">Report</th>
                                <th style="padding:12px;text-align:left;">Action</th>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">SonarQube Report</td>
                                <td style="padding:12px;border:1px solid #ddd;">
                                    <a href="${BUILD_URL}artifact/sonarqube-report.html">View Report</a>
                                </td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Backend Trivy Report</td>
                                <td style="padding:12px;border:1px solid #ddd;">
                                    <a href="${BUILD_URL}artifact/reports/trivy-backend.html">View Report</a>
                                </td>
                            </tr>

                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Frontend Trivy Report</td>
                                <td style="padding:12px;border:1px solid #ddd;">
                                    <a href="${BUILD_URL}artifact/reports/trivy-frontend.html">View Report</a>
                                </td>
                            </tr>
                        </table>

                        <p style="margin-top:25px;">
                            <a href="${BUILD_URL}"
                               style="background:#243447;color:white;padding:12px 20px;text-decoration:none;border-radius:5px;">
                               Open Jenkins Build
                            </a>
                        </p>

                        <p style="font-size:12px;color:#777;">
                            GreenX CI/CD Pipeline | Automated Email Notification
                        </p>

                    </div>
                </body>
                </html>
                """,

                to: "${EMAIL_TO}",
                mimeType: 'text/html',
                attachmentsPattern: 'sonarqube-report.html,reports/trivy-backend.html,reports/trivy-frontend.html'
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}",

                body: """
                <html>
                <body style="font-family:Arial,sans-serif;background:#f4f6f8;padding:20px;color:#243447;">
                    <div style="max-width:650px;margin:auto;background:white;padding:25px;border-radius:8px;">

                        <h2 style="color:#c0392b;">GreenX Pipeline Failed!</h2>

                        <table style="width:100%;border-collapse:collapse;">
                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Project</td>
                                <td style="padding:12px;border:1px solid #ddd;">GreenX</td>
                            </tr>
                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Build Number</td>
                                <td style="padding:12px;border:1px solid #ddd;">#${BUILD_NUMBER}</td>
                            </tr>
                            <tr>
                                <td style="padding:12px;border:1px solid #ddd;">Status</td>
                                <td style="padding:12px;border:1px solid #ddd;color:#c0392b;">FAILURE</td>
                            </tr>
                        </table>

                        <h3>Available Reports</h3>

                        <ul>
                            <li><a href="${BUILD_URL}artifact/sonarqube-report.html">SonarQube Report</a></li>
                            <li><a href="${BUILD_URL}artifact/reports/trivy-backend.html">Backend Trivy Report</a></li>
                            <li><a href="${BUILD_URL}artifact/reports/trivy-frontend.html">Frontend Trivy Report</a></li>
                        </ul>

                        <p><a href="${BUILD_URL}">Open Jenkins Build and Console Output</a></p>

                    </div>
                </body>
                </html>
                """,

                to: "${EMAIL_TO}",
                mimeType: 'text/html',
                attachmentsPattern: 'sonarqube-report.html,reports/trivy-backend.html,reports/trivy-frontend.html'
            )
        }
    }
}
