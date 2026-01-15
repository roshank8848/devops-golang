pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Go Calculator App...'
                sh 'go build -o calculator-app'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
                sh 'go test ./...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application...'
                // Simulation of deployment
                sh 'echo "Deployment simulated successfully."'
                // simulating artifact archiving
                archiveArtifacts artifacts: 'calculator-app', fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
