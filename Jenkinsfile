
pipeline {
    agent any

 environment {
        M2_HOME = '/opt/maven'
        PATH = "${M2_HOME}/bin:${PATH}"
        scannerHome = tool 'Sonar-Qube-Scanner'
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
 stage('SonarQube Analysis') {
            steps {

                // SonarQube Server Name
                withSonarQubeEnv('Sonar-Qube-Server') {

                    // Execute Sonar Scanner
                    sh """
                   mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                   -Dsonar.organization=umang-org \
                   -Dsonar.projectKey=Umang-Project
                                                    
                    """
                }
            }
        }

        
    }   
}

