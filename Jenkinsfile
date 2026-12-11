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
                bat '"C:/Users/Asus/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pip install -r requirements.txt'
            }
        }

        stage('Build') {
            steps {
                bat '"C:/Users/Asus/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m compileall app.py'
            }
        }

        stage('Test') {
            steps {
                bat '"C:/Users/Asus/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }
        failure {
            echo 'BUILD FAILED! Check Console Output.'
        }
    }
}