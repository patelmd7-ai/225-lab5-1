pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "cithit/patelmd7"
        IMAGE_TAG = "lab5-1-build-${BUILD_NUMBER}"
        KUBECONFIG = credentials('patelmd7-225')
    }

    stages {

        stage('Checkout') {
            steps {
                cleanWs()
                git branch: 'main',
                    url: 'https://github.com/patelmd7-ai/225-lab5-1.git'
            }
        }

        stage('Static Code Testing') {
            steps {
                sh '''
                    python3 -m pip install --user bandit
                    python3 -m bandit -r main.py
                '''
            }
        }

        stage('Python Syntax Test') {
            steps {
                sh '''
                    python3 -m py_compile main.py
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'roseaw-dockerhub') {
                        docker.build("${DOCKER_IMAGE}:${IMAGE_TAG}")
                    }
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'roseaw-dockerhub') {
                        def image = docker.image("${DOCKER_IMAGE}:${IMAGE_TAG}")
                        image.push()
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    sh """
                        sed -i 's|cithit/patelmd7:latest|${DOCKER_IMAGE}:${IMAGE_TAG}|g' deployment-dev.yaml
                        kubectl apply -f deployment-dev.yaml
                    """
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get pods
                    kubectl get svc
                '''
            }
        }
    }

    post {
        success {
            echo 'Lab 5.1 pipeline completed successfully!'
        }

        failure {
            echo 'Lab 5.1 pipeline failed. Check the console output.'
        }
    }
}
