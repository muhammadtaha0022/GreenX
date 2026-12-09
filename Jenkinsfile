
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




        stage('SonarQube HTML Report') {
    steps {
        withCredentials([
            string(
                credentialsId: 'sonarqube-token',
                variable: 'SONAR_TOKEN'
            )
        ]) {
            sh '''
                curl --fail --silent --show-error \
                    -u "$SONAR_TOKEN:" \
                    "http://54.234.134.239:9000/api/measures/component?component=GreenX&metricKeys=bugs,vulnerabilities,code_smells,coverage,duplicated_lines_density,ncloc" \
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
}
        
stage('Trivy Image Scan') {
    steps {
        sh '''
            docker run --rm \
                -v /var/run/docker.sock:/var/run/docker.sock \
                -v trivy-cache:/root/.cache/ \
                -v /opt/trivy-templates:/templates:ro \
                -v /var/lib/docker/volumes/jenkins_home/_data:/jenkins_home \
                aquasec/trivy:latest image \
                --format template \
                --template "@/templates/html.tpl" \
                --output "/jenkins_home/workspace/GreenX-CI/trivy-backend.html" \
                --severity HIGH,CRITICAL \
                --exit-code 0 \
                tahadevelopers/greenx-backend:${BUILD_NUMBER}

            docker run --rm \
                -v /var/run/docker.sock:/var/run/docker.sock \
                -v trivy-cache:/root/.cache/ \
                -v /opt/trivy-templates:/templates:ro \
                -v /var/lib/docker/volumes/jenkins_home/_data:/jenkins_home \
                aquasec/trivy:latest image \
                --format template \
                --template "@/templates/html.tpl" \
                --output "/jenkins_home/workspace/GreenX-CI/trivy-frontend.html" \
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



    }

    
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
        to: 'itfati07@gmail.com',
        attachmentsPattern: 'sonarqube-report.html,trivy-backend.html,trivy-frontend.html',
        mimeType: 'text/html'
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
