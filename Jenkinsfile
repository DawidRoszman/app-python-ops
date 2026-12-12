pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'hello-world-app'
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/DawidRoszman/app-python.git', branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(env.DOCKER_IMAGE)
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker rm -f hello-world-app || true'
                script {
                    docker.image("${env.DOCKER_IMAGE}:latest").run("--name hello-world-app -p 5000:5000")
                }
            }
        }
    }
}
