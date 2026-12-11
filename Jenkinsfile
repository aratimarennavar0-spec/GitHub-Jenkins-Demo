pipeline {
    agent any

    stages {
        stage('Compile & Run Java') {
            steps {
                bat 'javac HelloWorld.java'
                bat 'java HelloWorld'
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
