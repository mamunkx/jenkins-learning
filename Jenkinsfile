pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'

                checkout scm

                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'

                sh '''
                    chmod +x app.sh
                    ./app.sh
                '''
            }
        }
	stage('Code Review') {
            steps {
                echo 'Performing code review checks...'

                 sh '''
	         echo "Checking application file..."
		 test -f app.sh
		 echo "Basic checks passed!"
	         '''
	    }
	}

        stage('Test') {
            steps {
                echo 'Testing application...'

                sh '''
                    test -f app.sh
                    echo "Application file exists!"
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment simulation completed!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline successful!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
