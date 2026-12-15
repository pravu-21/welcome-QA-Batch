
pipeline {
    agent any

    environment {
        APP_NAME = 'welcome-qa-batch'
        NAMESPACE = 'jenkins-demo'
    }

    stages {

        stage('Deploy Application') {
            steps {
                sh '''
                    echo "Deploying Kubernetes Deployment..."

                    kubectl apply -f deployment.yaml

                    echo "Creating Kubernetes Service..."

                    kubectl apply -f service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/${APP_NAME} \
                    -n ${NAMESPACE} --timeout=120s
                '''
            }
        }

        stage('Check Pods and Service') {
            steps {
                sh '''
                    echo "Checking Pods..."

                    kubectl get pods -n ${NAMESPACE}

                    echo "Checking Service..."

                    kubectl get svc -n ${NAMESPACE}
                '''
            }
        }
    }
}
