pipeline {
    agent {
        label 'built-in'
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        REGISTRY = 'harbor.local:8085'
        PROJECT = 'jenkins-lab'
        IMAGE = 'my-nginx'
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
			-t $REGISTRY/$PROJECT/$IMAGE:build-$BUILD_NUMBER \
                        -t "$REGISTRY/$PROJECT/$IMAGE:latest" .
                '''
            }
        }
	
	stage('Push to Harbor') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'harbor-credentials',
                        usernameVariable: 'HARBOR_USER',
                        passwordVariable: 'HARBOR_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$HARBOR_PASS" |
                        docker login "$REGISTRY" \
                          -u "$HARBOR_USER" \
                          --password-stdin

                        docker push "$REGISTRY/$PROJECT/$IMAGE:build-$BUILD_NUMBER"
			docker push "$REGISTRY/$PROJECT/$IMAGE:latest"

			docker logout "$REGISTRY"
                    '''
                }
            }
        }
	
	stage('Deploy to Kubernetes') {
            steps {
		withCredentials([
            file(
                credentialsId: 'ingress-k3d-kubeconfig',
                variable: 'KUBECONFIG'
            )
        ]) {
            sh '''
                kubectl set image deployment/my-nginx \
                    nginx=$REGISTRY/$PROJECT/$IMAGE:build-$BUILD_NUMBER \
                    -n cicd-lab

                kubectl rollout status deployment/my-nginx \
                    -n cicd-lab \
                    --timeout=180s
            '''
        }               
            }
        }

    }
}
