pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', 
                url:
            }

        }

        stage('Check python version') {
            steps {
                sh 'python3 --version'
            }

        }
        stage('Create virtual environment') {
            steps {
                sh 'python3 -m venv venv'
            }
    
        }
    
        stage('Install dependencies') {
            steps {
                sh '''
                   venv/bin/activate
                   pip install --upgrade pip
                   pip install -r requirements.txt
                '''
            }
        }
    
        stage('Run Test Cases') {
            steps {
                sh '''
                    venv/bin/activate
                    pytest

                '''
            }
        }
    }
    post {
        success {
            echo 'Calculator CI pipeline successful'
        }
        failure {
            echo 'Pipeline failed '
        }
    
    }

}

