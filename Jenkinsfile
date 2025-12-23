pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout completed'
            }
        }

        stage('Build') {
            steps {
                sh 'echo Build stage completed'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Test stage completed'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ci-demo-app .'
            }
        }

        stage('Docker Run') {
            steps {
                sh 'docker run --rm ci-demo-app'
            }
        }
    }
}

