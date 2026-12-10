
pipeline {
    agent any

    stages {
        stage('Check Python') {
            steps {
                bat '"C:\\Users\\ommal\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\ommal\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\ommal\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
