pipeline {
    agent any

    environment {
        MAVEN_HOME = tool 'myMaven'
        PATH = "${env.MAVEN_HOME}/bin:${env.PATH}"
        DOCKER_IMAGE = 'suba3699/hello-world-python'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Build ${env.BUILD_NUMBER}"
                sh 'mvn --version'
                sh 'docker version'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Integration Test') {
            steps {
                sh 'mvn failsafe:integration-test failsafe:verify'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                sh 'ls -l target/*.jar'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build(
                        "${env.DOCKER_IMAGE}:${env.BUILD_TAG}"
                    )
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('', 'dockerhub') {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Build, tests, and Docker Hub push succeeded.'
        }
        failure {
            echo 'Pipeline failed. Check the first error above.'
        }
    }
}
