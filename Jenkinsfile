pipeline {
    agent any

    tools {
        maven 'Maven'   // make sure Maven is configured in Jenkins
    }

    stages {

        stage('Build') {
            steps {
                echo 'Building Java project...'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'mvn test'
            }
        }
    }
}
