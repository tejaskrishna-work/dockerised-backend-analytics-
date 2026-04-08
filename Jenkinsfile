pipeline {
    agent any

    stages {
        stage('Check Tools') {
            steps {
                bat 'docker version'
                bat 'kubectl cluster-info'
                bat 'kubectl get nodes'
            }
        }
    }
}