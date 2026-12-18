pipeline {
    agent none

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Python CI') {
            agent { label 'python' }

            stages {
                stage('Checkout') {
                    steps {
                        checkout scm
                    }
                }

                stage('Install Dependencies') {
                    steps {
                        sh '''
                            python3 -m venv .venv
                            .venv/bin/pip install -r requirements.txt
                        '''
                    }
                }

                stage('Run Tests') {
                    steps {
                        sh '.venv/bin/python -m pytest -v'
                    }
                }
            }
        }

        stage('Docker Build') {
            agent { label 'docker' }

            steps {
                checkout scm

                sh 'docker build -t jenkins-app:${BUILD_NUMBER} .'
            }
        }
    }
}
