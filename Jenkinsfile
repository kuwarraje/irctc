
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
                sh 'mvn clean package'
            }
        }
 
            steps {

                // SonarQube Server Name
                withSonarQubeEnv('Sonar-Qube-Server') {

               
                environment {
                       scannerHome = tool 'Sonar-Qube-Scanner '
                     }

                 steps {
                       withSonarQubeEnv('Sonar-Qube-Server') {
                       sh '${scannerHome}/bin/sonar-scanner'
                }
            }
 

        
    }   
}

