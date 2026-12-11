pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking application source code'
                checkout scm
            }
        }

        stage('Install Dependencies and Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r app/requirements.txt
                    .venv/bin/pip install pytest
                    .venv/bin/pytest -v tests/
                '''
            }
        }

        stage('Build and Deploy') {
            steps {
                sh '''
                    ansible-playbook \
                    -i localhost, \
                    -c local \
                    ansible/deploy.yml
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh 'curl --fail http://localhost:5010/health'
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD pipeline failed. Check the console output.'
        }
    }
}
