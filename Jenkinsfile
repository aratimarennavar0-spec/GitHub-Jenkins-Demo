pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Build') {
            steps {
                bat 'python -m compileall app.py'
            }
        }

        stage('Test') {
            steps {
                bat 'python -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'BUILD AND TEST SUCCESSFUL!'
        }
        failure {
            echo 'BUILD OR TEST FAILED!'
        }
    }
}