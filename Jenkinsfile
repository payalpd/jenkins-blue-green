pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'payalpd12345/bluegreendeployment'
        APP_SERVER = 'ec2-user@13.126.59.4'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/payalpd/jenkins-blue-green.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.TAG = "${BUILD_NUMBER}"

                    sh """
                        docker build -t ${DOCKER_IMAGE}:${TAG} .
                    """
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withDockerRegistry([
                    credentialsId: 'dockerhub',
                    url: 'https://index.docker.io/v1/'
                ]) {
                    sh """
                        docker push ${DOCKER_IMAGE}:${TAG}
                    """
                }
            }
        }

        stage('Blue Green Deployment') {
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=accept-new \
                        ${APP_SERVER} \
                        'sudo -n /opt/bluegreen/deploy.sh ${DOCKER_IMAGE} ${TAG}'
                    """
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=accept-new \
                        ${APP_SERVER} \
                        'curl -f http://localhost/ && cat /opt/bluegreen/active-color'
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Blue Green deployment successful!'
        }

        failure {
            echo 'Deployment failed. Check console output.'
        }
    }
}
