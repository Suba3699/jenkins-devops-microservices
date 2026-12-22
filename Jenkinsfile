pipeline {
    agent any
    environment {
        dockerHome = tool 'myDocker'
        mavenHome = tool 'myMaven'
        PATH = "$dockerHome/bin:$mavenHome/bin:$PATH"
    }
    stages {
        stage('Checkout') {
            steps {
                sh "mvn --version"
                sh "docker version"
                echo "BUILD_NUMBER - $env.BUILD_NUMBER"
                echo "BUILD_ID - $env.BUILD_ID"
                echo "BUILD_TAG - $env.BUILD_TAG"
                echo "JOB_NAME - $env.JOB_NAME"
                echo "BUILD_URL - $env.BUILD_URL"
            }
        }
        stage ('Compile') {
            steps {
                sh 'mvn org.apache.maven.plugins:maven-dependency-plugin:3.8.1:tree -Dverbose -Dincludes=com.sun.xml.bind:jaxb-osgi'
                sh "mvn clean compile"
            }
        }
        stage ('Test') {
            steps {
                sh "mvn test"
            }
        }
        stage ('Integration Test') {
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
