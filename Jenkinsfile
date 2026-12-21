pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat '"C:\Users\aks\AppData\Local\Programs\Python\Python314\python.exe" first.py'
            }
        }

        stage('Test') {
            steps {
                bat 'echo "Executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
