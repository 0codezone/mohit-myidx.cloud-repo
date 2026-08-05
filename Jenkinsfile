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

        stage('Show Files') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t mohit-myidx.cloud:latest .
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
                --name mohit-myidx.cloud-container \
                -p 8083:80 \
                mohit-myidx-cloud
                '''
            }
        }
        
        stage('Hello') {
            steps {
                echo 'Code run Successful'
            }
        }
    }
}
