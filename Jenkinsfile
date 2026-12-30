pipeline {
    agent any

    triggers {
        githubPush()
        cron('H 0 25 * *')
    }

    environment {
        DOCKER_IMAGE  = "ranjith41/analytics-webapp"
        K8S_MASTER_IP = "44.243.85.194"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'master', url: 'https://github.com/Ranjithmurthy41/analytics-website.git'
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${env.BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest ."
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:${env.BUILD_NUMBER}"
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sshagent(['aws-ssh-key-c2']) {
                    sh """
                        scp -o StrictHostKeyChecking=no k8s-deploy.yaml ubuntu@${K8S_MASTER_IP}:/home/ubuntu/k8s-deploy.yaml
                        ssh -o StrictHostKeyChecking=no ubuntu@${K8S_MASTER_IP} '
                            kubectl apply -f /home/ubuntu/k8s-deploy.yaml
                            kubectl rollout restart deployment/analytics-web-deploy
                            kubectl rollout status deployment/analytics-web-deploy
                        '
                    """
                }
            }
        }
    }
}
