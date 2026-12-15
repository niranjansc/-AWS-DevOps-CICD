
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'scniranjan/aws-devops-cicd'
        DOCKER_CLI = 'C:\\Users\\niran\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        KUBECTL_CLI = 'C:\\Users\\niran\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER_CLI%" build -t %IMAGE_NAME%:%BUILD_NUMBER% -t %IMAGE_NAME%:latest -f docker/Dockerfile .'
            }
        }

        stage('Test Application') {
            steps {
                bat '"%DOCKER_CLI%" rm -f aws-devops-ci-test 2>NUL || exit /B 0'

                bat '"%DOCKER_CLI%" run -d --name aws-devops-ci-test -p 5001:5000 %IMAGE_NAME%:%BUILD_NUMBER%'

                bat 'powershell -NoProfile -Command "Start-Sleep -Seconds 5"'

                bat '''powershell -NoProfile -Command "$r = Invoke-RestMethod http://localhost:5001/health; if ($r.status -ne 'Healthy') { exit 1 }"'''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds-v2',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    bat 'powershell -NoProfile -ExecutionPolicy Bypass -Command "$env:DOCKERHUB_TOKEN | & $env:DOCKER_CLI login --username $env:DOCKERHUB_USER --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"'

                    bat '"%DOCKER_CLI%" push %IMAGE_NAME%:%BUILD_NUMBER%'

                    bat '"%DOCKER_CLI%" push %IMAGE_NAME%:latest'

                    bat '"%DOCKER_CLI%" logout'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig-local',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    bat '"%KUBECTL_CLI%" --context=docker-desktop set image deployment/aws-devops-app aws-devops-cicd=%IMAGE_NAME%:%BUILD_NUMBER%'

                    bat '"%KUBECTL_CLI%" --context=docker-desktop rollout status deployment/aws-devops-app --timeout=180s'

                    bat '"%KUBECTL_CLI%" --context=docker-desktop get pods'

                    bat '"%KUBECTL_CLI%" --context=docker-desktop get services'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                bat '''powershell -NoProfile -Command "$r = Invoke-RestMethod http://localhost:30298/health; if ($r.status -ne 'Healthy') { exit 1 }; Write-Output 'Application is Healthy'"'''
            }
        }
    }

    post {
        always {
            bat '"%DOCKER_CLI%" rm -f aws-devops-ci-test 2>NUL || exit /B 0'
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
