pipeline {
    agent any

    environment {
        PATH = "/usr/local/go/bin:${env.PATH}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'go build -o myapp .'
            }
        }

        stage('Test') {
            steps {
                sh 'go test ./...'
            }
        }

        stage('Deploy to EC2') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'ec2-ssh-key',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh """
                        set -e
                        chmod 600 "$SSH_KEY"
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${SSH_USER}@16.179.58.82 "sudo systemctl stop myapp.service || true"
                        scp -i "$SSH_KEY" -o StrictHostKeyChecking=no myapp ${SSH_USER}@16.179.58.82:/opt/myapp/myapp
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${SSH_USER}@16.179.58.82 "chmod +x /opt/myapp/myapp && sudo systemctl daemon-reload && sudo systemctl restart myapp.service && sudo systemctl is-active myapp.service"
                    """
                }
            }
        }
    }
}
