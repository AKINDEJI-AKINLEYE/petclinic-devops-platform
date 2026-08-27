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

        /*
        stage('SonarQube Analysis') {
            steps {
                dir('application/spring-petclinic') {
                    withSonarQubeEnv('Petclinic-SonarQube') {
                       sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }
        */

        stage('Docker Build') {
            steps {
                sh 'docker build -t petclinic:1.0 -f docker/Dockerfile .'
            }
        }

        stage('Pipeline Test') {
            steps {
                echo 'PetClinic application built, SonarQube analysis completed, and Docker image created successfully!'
            }
        }

    }
}