
pipeline {
    agent any

    environment {
        DOCKER = '/usr/local/bin/docker'
        PATH = '/Applications/Docker.app/Contents/Resources/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Running Python application...'
                sh 'python3 app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh '${DOCKER} build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image...'
                sh '${DOCKER} push localhost:5000/abh-app:1'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
