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
		sh "docker build -t registry.iximiuz.com/test-go ."
            }
        }
	stage('Push') {
            steps {
                sh "docker push registry.iximiuz.com/test-go"
            }
        }
	stage('Deploy') {
	    steps {
	        withCredentials([sshUserPrivateKey(
			credentialsId: 'target-ssh',
			keyFileVariable: 'SSH_KEY',
			usernameVariable: 'SSH_USER'
		)]) {
			sh 'ansible-playbook -i hosts.ini --private-key=$SSH_KEY --user=$SSH_USER playbook.yml'
		}
	    }
	}
    }
}
