pipeline {
    agent none

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            agent { label 'python' }

            steps {
                checkout scm
            }
        }
    }
}
