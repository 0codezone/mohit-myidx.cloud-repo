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

        stage('Hello') {
            steps {
                echo 'Code Download Successful'
            }
        }
    }
}
