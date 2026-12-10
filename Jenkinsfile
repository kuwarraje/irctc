
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK21'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/kuwarraje/irctc.git'
            }
        }

        stage('Build WAR') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Verify WAR') {
            steps {
                sh 'ls -lh target/*.war'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.war',
                             fingerprint: true
        }
        failure {
            echo 'WAR file build failed!'
        }
    }
}

