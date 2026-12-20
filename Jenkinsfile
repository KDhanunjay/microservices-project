pipeline {
    agent any

    stages {
        stage('Build & Tag Docker Image') {
            steps {
                script {
                        sh "docker build -t 585688243801.dkr.ecr.us-east-1.amazonaws.com/adservice:latest ."
                }
            }
        }
        stage('Docker Login') {
            steps {
                script {
                    sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 585688243801.dkr.ecr.us-east-1.amazonaws.com'
                    }
                }
            }        
        stage('Push Docker Image') {
            steps {
                script {
                        sh "docker push 585688243801.dkr.ecr.us-east-1.amazonaws.com/adservice:latest "
                }
            }
        }
    }
}
