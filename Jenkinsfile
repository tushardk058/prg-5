pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/tushardk058/prg-5.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Start App') {
            steps {
                sh 'npm start'
            }
        }
    }
}