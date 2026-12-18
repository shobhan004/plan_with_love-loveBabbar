pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout from GitHub'
            }
        }

        stage('Creating Image') {
            steps {
                sh 'docker build -t jenkins-plan-with-love .'
            }
        }

        stage('Deploying Container') {
            steps {
                sh 'docker rm -f jenkins-plan || true'
                sh 'docker run -d -p 3000:5173 --name jenkins-plan jenkins-plan-with-love'
            }
        }
    }
}
