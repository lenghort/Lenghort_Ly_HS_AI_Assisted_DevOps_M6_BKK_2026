pipeline {
    agent any

    environment {
        IMAGE_NAME = "docker.io/lenghort/cs406-app"
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    stages {
        stage('Install') {
            steps {
                sh 'npm install express'
            }
        }

        stage('Test') {
            steps {
                sh 'node --test'
            }
        }

        stage('Build Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('Deploy to Target (systemd)') {
            steps {
                sh 'ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i hosts.ini playbook.yml'
            }
        }

        stage('Deploy to Docker VM') {
            steps {
                sh """
                    ssh -o StrictHostKeyChecking=no laborant@docker "
                        docker pull ${IMAGE_NAME}:${IMAGE_TAG} &&
                        docker rm -f myapp || true &&
                        docker run -d --name myapp --restart unless-stopped -p 4444:4444 ${IMAGE_NAME}:${IMAGE_TAG}
                    "
                """
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([string(credentialsId: 'k8s-token', variable: 'K8S_TOKEN')]) {
                    sh """
                        sed -i 's|docker.io/lenghort/cs406-app:[^[:space:]]*|${IMAGE_NAME}:${IMAGE_TAG}|g' k8s.yaml
                        kubectl --server=https://kubernetes:6443 --insecure-skip-tls-verify=true --token="\$K8S_TOKEN" delete pod myapp --ignore-not-found=true
                        kubectl --server=https://kubernetes:6443 --insecure-skip-tls-verify=true --token="\$K8S_TOKEN" apply -f k8s.yaml
                        kubectl --server=https://kubernetes:6443 --insecure-skip-tls-verify=true --token="\$K8S_TOKEN" rollout status deployment/myapp --timeout=120s
                    """
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
