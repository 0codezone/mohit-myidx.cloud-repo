pipeline {
    agent any

    environment {
        IMAGE_NAME = 'mohit-myidx-cloud-docker'
        CONTAINER_NAME = 'mohit-myidx-cloud-docker-container'
        HOST_PORT = '8083'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Verify Code') {
            steps {
                sh '''
                    set -e

                    echo "Current directory:"
                    pwd

                    echo "Latest commit:"
                    git log --oneline -1

                    echo "Project files:"
                    ls -la
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -e

                    echo "Building Docker image..."

                    docker build --pull \
                        -t ${IMAGE_NAME}:latest .

                    echo "Docker image created successfully:"
                    docker images ${IMAGE_NAME}
                '''
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                    echo "Checking old container..."

                    if docker ps -q -f name=^${CONTAINER_NAME}$ | grep -q .; then
                        echo "Stopping old running container..."
                        docker stop ${CONTAINER_NAME}
                    else
                        echo "No running old container found."
                    fi
                '''
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                    echo "Checking container..."

                    if docker ps -aq -f name=^${CONTAINER_NAME}$ | grep -q .; then
                        echo "Removing old container..."
                        docker rm ${CONTAINER_NAME}
                    else
                        echo "No old container found."
                    fi
                '''
            }
        }

        stage('Run New Container') {
            steps {
                sh '''
                    set -e

                    echo "Starting new container..."

                    docker run -d \
                        --restart unless-stopped \
                        --name ${CONTAINER_NAME} \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:latest

                    echo "Container started."
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    set -e

                    echo "Waiting for application..."
                    sleep 3

                    echo "Container status:"
                    docker ps --filter name=^${CONTAINER_NAME}$

                    echo "Testing application..."

                    if curl -f http://127.0.0.1:${HOST_PORT}/; then
                        echo ""
                        echo "================================="
                        echo "DEPLOYMENT SUCCESSFUL"
                        echo "================================="
                    else
                        echo ""
                        echo "================================="
                        echo "DEPLOYMENT FAILED"
                        echo "================================="

                        echo "Container logs:"
                        docker logs ${CONTAINER_NAME} || true

                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo 'Docker deployment completed successfully.'
        }

        failure {
            echo 'Docker deployment FAILED. Check the failed stage and logs.'
        }

        always {
            echo 'Pipeline finished.'
        }
    }
}
