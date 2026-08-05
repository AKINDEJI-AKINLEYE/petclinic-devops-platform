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

        stage('Pipeline Test') {
            steps {
                echo 'PetClinic application built successfully!'
            }
        }

    }
}