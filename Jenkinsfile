pipeline {
    agent any
    tools {
        go "1.27.3"
    }
    environment {
        DOCKER_REPO = "docker.io/lenghort/cs406-app"
        IMAGE_TAG   = "${DOCKER_REPO}:${BUILD_NUMBER}"
    }
    stages {
        stage('Test') {
            steps {
                sh 'go test ./...'
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t "$IMAGE_TAG" .'
            }
        }
        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'HUB_USER',
                    passwordVariable: 'HUB_TOKEN'
                )]) {
                    sh '''
                        set +x
                        printf '%s' "$HUB_TOKEN" | docker login --username "$HUB_USER" --password-stdin
                        docker push "$IMAGE_TAG"
                        docker logout
                    '''
                }
            }
        }
        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'target-ssh',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
                            -i "$SSH_KEY" "${SSH_USER}@docker" "
                                docker pull ${IMAGE_TAG} &&
                                docker rm -f cs406-app 2>/dev/null || true &&
                                docker run -d --name cs406-app -p 4444:4444 ${IMAGE_TAG}
                            "
                    '''
                }
            }
        }
    }
}
