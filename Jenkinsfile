pipeline {
    agent {
         docker { 
            image 'maven:3.8.8-eclipse-temurin-8'
            args "--entrypoint=''"
         }
        
    environment {
        dockerHome = tool 'myDocker'
        mavenHome = tool 'myMaven'
        PATH = "$dockerHome/bin:$mavenHome/bin:$PATH"
    }
    stages {
        stage('Checkout') {
            steps {
                echo "Build"
                sh "mvn --version"
                sh "docker version"
                echo "PATH - $PATH"
                echo "BUILD_NUMBER - $env.BUILD_NUMBER"
                echo "BUILD_ID - $env.BUILD_ID"
                echo "BUILD_TAG - $env.BUILD_TAG"
                echo "JOB_NAME - $env.JOB_NAME"
                echo "BUILD_URL - $env.BUILD_URL"
            }
        }
        stage ('Compile') {
            steps {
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
                sh "mvn failsafe:Integration-Test failsafe:verify"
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
}
