
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t cloudtech-website:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    docker stop cloudtech-website || true
                    docker rm cloudtech-website || true

                    docker run -d \
                    --name cloudtech-website \
                    -p 80:80 \
                    cloudtech-website:latest
                '''
            }
        }
    }
}
