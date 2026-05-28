pipeline {
    agent any

    tools {
        maven 'Maven 3.9'
        jdk 'JDK 17'
    }

    environment {
        APP_NAME = 'spring-boot-app'
        BUILD_DIR = 'target'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Branch: ${env.GIT_BRANCH} | Commit: ${env.GIT_COMMIT[0..7]}"
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile -q'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests -q'
                archiveArtifacts artifacts: "${BUILD_DIR}/*.jar", fingerprint: true
            }
        }
    }

    post {
        success {
            echo "Build ${env.BUILD_NUMBER} concluído com sucesso."
        }
        failure {
            echo "Build ${env.BUILD_NUMBER} falhou. Verificar logs."
        }
    }
}
