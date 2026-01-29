pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub repository'
                git branch: 'main',
                    url: 'https://github.com/your-username/your-repo-name.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage started'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'echo Tests executed successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage completed'
            }
        }
    }
}
