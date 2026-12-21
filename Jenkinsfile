
pipeline {
    agent any

    stages {

        stage('Deploy To Kubernetes') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                      --region ap-south-1 \
                      --name EKS-1

                    kubectl apply \
                      -f deployment-service.yml \
                      -n webapps
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments -n webapps
                    kubectl get pods -n webapps
                    kubectl get svc -n webapps
                '''
            }
        }
    }
}
