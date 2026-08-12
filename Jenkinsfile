pipeline {
    agent any

    stages {

        stage('Check Java') {
            steps {
                sh 'java -version'
            }
        }

        stage('Check Git') {
            steps {
                sh 'git --version'
            }
        }

        stage('Build Application') {
            steps {
                dir('application/spring-petclinic') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t petclinic:1.0 -f docker/Dockerfile .'
            }
        }

        stage('Pipeline Test') {
            steps {
                echo 'PetClinic application built and Docker image created successfully!'
            }
        }

    }
}