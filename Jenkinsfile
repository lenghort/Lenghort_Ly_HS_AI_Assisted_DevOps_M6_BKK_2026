pipeline {
    agent any

    tools {
        go '1.27.3'
    }

    environment {
        IMAGE_NAME = "docker.io/lenghort/cs406-app"
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    stages {
        stage('Test') {
            steps {
                sh 'go test ./...'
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

        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig(
                    credentialsId: 'k8s-token',
                    serverUrl: 'https://kubernetes:6443'
                ) {
                    sh """
                        sed -i 's|docker.io/lenghort/cs406-app:[^[:space:]]*|${IMAGE_NAME}:${IMAGE_TAG}|g' pod.yaml
                        kubectl delete pod myapp --ignore-not-found=true
                        kubectl apply -f pod.yaml
                        kubectl wait --for=condition=Ready pod/myapp --timeout=120s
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
