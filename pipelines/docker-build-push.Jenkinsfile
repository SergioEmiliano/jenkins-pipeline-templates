pipeline {
    agent any

    environment {
        REGISTRY      = 'docker.io'
        IMAGE_NAME    = "${REGISTRY}/${DOCKER_USER}/${APP_NAME}"
        IMAGE_TAG     = "${env.BUILD_NUMBER}"
        IMAGE_LATEST  = "${IMAGE_NAME}:latest"
        IMAGE_VERSIONED = "${IMAGE_NAME}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh "docker build -t ${IMAGE_VERSIONED} -t ${IMAGE_LATEST} ."
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        echo "${DOCKER_PASS}" | docker login ${REGISTRY} -u "${DOCKER_USER}" --password-stdin
                        docker push ${IMAGE_VERSIONED}
                        docker push ${IMAGE_LATEST}
                    """
                }
            }
        }

        stage('Cleanup') {
            steps {
                sh "docker rmi ${IMAGE_VERSIONED} ${IMAGE_LATEST} || true"
            }
        }
    }

    post {
        success {
            echo "Imagem ${IMAGE_VERSIONED} publicada com sucesso."
        }
        failure {
            echo "Falha no pipeline Docker. Build: ${env.BUILD_NUMBER}"
        }
    }
}
