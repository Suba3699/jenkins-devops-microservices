pipeline {
    agent any
    environment {
        dockerHome = tool 'myDocker'
        PATH = "${dockerHome}/bin:${env.PATH}"
    }
    stages {
        stage('Checkout') {
            steps {
                sh "docker version"
                echo "BUILD_NUMBER - $env.BUILD_NUMBER"
                echo "BUILD_ID - $env.BUILD_ID"
                echo "BUILD_TAG - $env.BUILD_TAG"
                echo "JOB_NAME - $env.JOB_NAME"
                echo "BUILD_URL - $env.BUILD_URL"
            }
        }
        stage ('Compile') {
            agent {
                docker {
                    image 'maven:3.8.8-eclipse-temurin-8'
                    args "--entrypoint=''"
                }
            }
            steps {
                sh 'mvn --version'
                sh "mvn clean compile"
            }
        }
        stage ('Test') {
            agent {
                docker {
                    image 'maven:3.8.8-eclipse-temurin-8'
                    args "--entrypoint=''"
                }
            }
            steps {
                sh "mvn test"
            }
        }
        stage ('Integration Test') {
            agent {
                docker {
                    image 'maven:3.8.8-eclipse-temurin-8'
                    args "--entrypoint=''"
                }
            }
            steps {
                sh "mvn failsafe:integration-test failsafe:verify"
            }
        }
        stage ('Build Docker Image') {
            steps {
                script{
                    dockerImage=docker.build("suba3699/hello-world-python:${env.BUILD_TAG}")
                }
            }
        }
        stage ('Push Docker Image') {
            steps {
                script{
                    docker.withRegistry('', 'dockerhub') {
                        dockerImage.push();
                        dockerImage.push('latest');
                    }
                }
            }
        }
    }
    
        post {
            always {
                echo "Im awsome. Irun always"
            }
            success { 
                echo "I run when you are successful"
            }
            failure { 
                echo "I run when u fail"
            }
    }
 }
