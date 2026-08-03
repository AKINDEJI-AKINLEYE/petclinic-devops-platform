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

        stage('Pipeline Test') {
            steps {
                echo 'Jenkins is working successfully!'
            }
        }

    }
}