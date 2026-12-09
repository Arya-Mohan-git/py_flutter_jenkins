pipeline {
    agent any

    environment {
        PATH = "/home/aryas/flutter/bin:${env.PATH}"
    }

    
    stages {

        // stage('Checkout') {
        //     steps {
        //         git branch: 'main',
        //             url: 'https://github.com/Arya-Mohan-git/py_flutter_jenkins.git'
        //     }
        // }

        stage('Install Dependencies') {
            steps {
                sh '''
                    flutter pub get
                '''
            }
        }

        stage('Code Analysis') {
            steps {
                sh '''
                    flutter analyze
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    flutter test
                '''
            }
        }

        stage('Build Verification') {
            steps {
                sh '''
                    dart format --output=none --set-exit-if-changed . 
                '''
            }
        }

    }

    post {
        success {
            echo 'Flutter application pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}