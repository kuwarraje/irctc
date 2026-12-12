
pipeline {
    agent any

    environment {
        M2_HOME = '/opt/maven'
        PATH = "${M2_HOME}/bin:${PATH}"
    }

    stages {

        // Stage 1: Git Checkout
        stage('Git Checkout') {
            steps {
                echo 'Checking out source code from GitHub'

                git branch: 'main',
                    url: 'https://github.com/kuwarraje/irctc.git'
            }
        }

        // Stage 2: Maven Build
        stage('Build WAR') {
            steps {
                echo 'Maven build started'

                sh 'mvn clean package'

                echo 'Maven build completed'
            }
        }

        // Stage 3: SonarQube Analysis
        stage('SonarQube Analysis') {

            environment {
                scannerHome = tool 'Sonar-Qube-Scanner'
            }

            steps {
                withSonarQubeEnv('Sonar-Qube-Server') {

                    withCredentials([
                        string(
                            credentialsId: 'Sonar-Qube-Token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {

                        sh '''
                            echo "Starting SonarQube Analysis"

                            ${scannerHome}/bin/sonar-scanner
                        '''
                    }
                }
            }
        }
    }

    // Post Build Actions
    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline execution finished.'
        }
    }
}

