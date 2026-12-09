pipeline {
    agent any

    tools {
        go "1.27.3"
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Test') {
            steps {
                sh "go test ./..."
            }
        }
        stage('Build') {
            steps {
                sh "go build -o main main.go"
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
			mkdir -p ~/.ssh
			ssh-keyscan -H target >> ~/.ssh/known_hosts
			scp -i $SSH_KEY main $SSH_USER@target:~/main.new
			ssh -i $SSH_KEY $SSH_USER@target 'mv ~/main.new ~/main && sudo systemctl restart myapp.service'
			'''
		}
	    }
	}
    }
}
