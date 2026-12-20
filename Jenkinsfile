pipeline {
    agent {
        label 'built-in'
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = 'arwaalabbasi/arwa-nginx'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t "$IMAGE:build-$BUILD_NUMBER" \
                      -t "$IMAGE:latest" .
                '''
            }
        }

	stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'k3d-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl set image deployment/my-first-deployment \
                          nginx="$IMAGE:build-$BUILD_NUMBER"
                        kubectl rollout status deployment/my-first-deployment \
                          --timeout=120s
                    '''
                }
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE:build-$BUILD_NUMBER"
                        docker push "$IMAGE:latest"

                        docker logout
                    '''
                }
            }
        }

    }
}
