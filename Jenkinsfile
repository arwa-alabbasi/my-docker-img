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
