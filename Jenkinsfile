pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Compiling Code...'
                bat 'javac src/Main.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Program...'
                bat 'java -cp src Main'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy Stage Completed'
            }
        }
    }
}
