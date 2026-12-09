pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/SamikshaSam52/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:/Users/HP/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:/Users/HP/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}