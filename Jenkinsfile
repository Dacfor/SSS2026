// Pipeline che costruisce le immagini dei microservizi del lab 04.
// I tag v1 sono quelli che si aspetta il docker-compose.yaml.
pipeline {
    agent any

    stages {
        stage('Build Frontend') {
            steps {
                sh 'docker build -t banking-frontend:v1 04-docker-compose/frontend'
            }
        }

        stage('Build Backend') {
            steps {
                sh 'docker build -t banking-backend:v1 04-docker-compose/backend'
            }
        }

        // prima il proxy non veniva costruito qui: lo aggiungo
        stage('Build Proxy') {
            steps {
                sh 'docker build -t banking-proxy:v1 04-docker-compose/reverse_proxy'
            }
        }
    }
}
