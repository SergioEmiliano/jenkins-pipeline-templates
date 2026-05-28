pipeline {
    agent any

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Ambiente de deploy')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Pular testes')
    }

    environment {
        REGISTRY   = 'docker.io'
        APP_NAME   = 'spring-boot-app'
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        IMAGE_NAME = "${REGISTRY}/${DOCKER_USER}/${APP_NAME}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            when {
                expression { !params.SKIP_TESTS }
            }
            steps {
                sh 'mvn test -q'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build & Package') {
            steps {
                sh 'mvn package -DskipTests -q'
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        echo "${DOCKER_PASS}" | docker login ${REGISTRY} -u "${DOCKER_USER}" --password-stdin
                        docker push ${IMAGE_NAME}
                    """
                }
            }
        }

        stage('Deploy Staging') {
            when {
                expression { params.ENVIRONMENT == 'staging' }
            }
            steps {
                sshagent(['staging-server-key']) {
                    sh """
                        ssh user@staging-server '
                            docker pull ${IMAGE_NAME} &&
                            docker stop ${APP_NAME} || true &&
                            docker rm ${APP_NAME} || true &&
                            docker run -d --name ${APP_NAME} -p 8080:8080 --restart unless-stopped ${IMAGE_NAME}
                        '
                    """
                }
            }
        }

        stage('Deploy Production') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            input {
                message "Confirmar deploy em produção?"
                ok "Deploy"
            }
            steps {
                sshagent(['production-server-key']) {
                    sh """
                        ssh user@production-server '
                            docker pull ${IMAGE_NAME} &&
                            docker stop ${APP_NAME} || true &&
                            docker rm ${APP_NAME} || true &&
                            docker run -d --name ${APP_NAME} -p 8080:8080 --restart unless-stopped ${IMAGE_NAME}
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deploy ${params.ENVIRONMENT} finalizado. Build: ${env.BUILD_NUMBER}"
        }
        failure {
            echo "Falha no pipeline. Ambiente: ${params.ENVIRONMENT} | Build: ${env.BUILD_NUMBER}"
        }
        always {
            sh "docker rmi ${IMAGE_NAME} || true"
        }
    }
}
