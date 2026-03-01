pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ecc-api .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f ecc-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name ecc-container ecc-api'
            }
        }

    }
}
