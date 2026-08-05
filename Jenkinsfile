pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-pat',
                    url: 'https://github.com/0codezone/mohit-myidx.cloud-repo.git'
            }
        }

        stage('Verify Latest Commit') {
            steps {
                sh '''
                pwd
                git log --oneline -1
                ls -la
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build --pull --no-cache \
                -t mohit-myidx-cloud:latest .
                '''
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop mohit-myidx.cloud-container || true
                '''
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                docker rm mohit-myidx.cloud-container || true
                '''
            }
        }

        stage('Run New Container') {
            steps {
                sh '''
                docker run -d \
                --restart unless-stopped \
                --name mohit-myidx-cloud-container \
                -p 127.0.0.1:8083:80 \
                mohit-myidx-cloud:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                docker ps
                docker images | grep mohit-myidx-cloud
                '''
            }
        }
    }
}
