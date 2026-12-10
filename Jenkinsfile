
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

        
    }   
}

