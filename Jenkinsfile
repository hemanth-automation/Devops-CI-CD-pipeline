pipeline {
    agent any

    tools {
        maven 'Maven-Local'
    }

    stages {

        stage('Clone Git Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/hemanth-automation/Devops-CI-CD-pipeline.git'
            }
        }

        stage('Check Maven') {
            steps {
                bat 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                dir('cicd-app') {
                    bat 'mvn clean package'
                }
            }
        } 
        stage('Check Docker') {
           steps {
               bat 'docker --version'
               bat 'docker info'
          }
       } 
       
        stage('docker build'){
           steps {
              dir('cicd-app') {
                 bat 'docker build -t cicd-app:1.0 .'
             }
          }
       } 
       
       stage('Docker Run') {
          steps {
               bat 'docker rm -f cicd-app-container 2>NUL || exit /b 0'
              bat 'docker run --name cicd-app-container cicd-app:1.0'
           }
        } 

    }
}