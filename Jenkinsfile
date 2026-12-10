
pipeline {
    agent any

    tools {
        maven 'Maven'
         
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

