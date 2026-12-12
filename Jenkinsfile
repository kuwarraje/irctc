
pipeline {
    agent any

    environment {
        M2_HOME = '/opt/maven'
        PATH = "${M2_HOME}/bin:${PATH}"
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
                echo 'Build started'
                sh 'mvn clean package'
                echo 'Build completed'
            }
        }

        stage('SonarQube Analysis') {
            environment {
                scannerHome = tool 'Sonar-Qube-Scanner'
            }

            steps {
                withSonarQubeEnv('Sonar-Qube-Server') {
                    sh '${scannerHome}/bin/sonar-scanner'
                }
            }
        }

    }
}

