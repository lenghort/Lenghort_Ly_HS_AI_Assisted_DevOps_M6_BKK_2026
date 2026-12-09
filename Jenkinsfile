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
                sh "go build -o myapp main.go"
            }
        }
	stage('Deploy') {
	    steps {
	        sh 'scp main laborant@target:~'
	    }
	}
    }
}
