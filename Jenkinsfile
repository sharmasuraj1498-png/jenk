pipeline {
    agent any
    environment {
        IMAGE = "<dockerhub-username>/flask-app"
        TAG = "${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }
        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                    usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push $IMAGE:$TAG'
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
                sh 'kubectl set image deployment/flask-app flask-container=$IMAGE:$TAG'
                sh 'kubectl rollout status deployment/flask-app'
            }
        }
    }
    post {
        failure {
            sh 'kubectl rollout undo deployment/flask-app || true'
        }
    }
}