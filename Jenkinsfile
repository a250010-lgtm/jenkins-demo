pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching Code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application'
                bat 'python hello.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests'
                bat 'python test.py'
            }
        }
    }
}
