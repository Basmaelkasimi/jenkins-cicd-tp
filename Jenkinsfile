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

        stage('Docker Push') {
            agent { label 'docker' }

            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker tag jenkins-app:${BUILD_NUMBER} \
                            "$DOCKER_USER/jenkins-app:${BUILD_NUMBER}"

                        docker push "$DOCKER_USER/jenkins-app:${BUILD_NUMBER}"

                        docker logout
                    '''
                }
            }
        }
    }
}
