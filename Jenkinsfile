pipeline {
    agent any

    stages {
        stage('Test Connection') {
            steps {
                echo '✅ Jenkins Pipeline Triggered Successfully!'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Node Version') {
            steps {
                sh 'node -v || echo "Node not installed"'
                sh 'npm -v || echo "NPM not installed"'
            }
        }

        stage('Dummy Build') {
            steps {
                echo '🚀 Simulating build process...'
                sh 'echo "Building frontend..."'
                sh 'sleep 5'
                echo '🎉 Build complete!'
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline executed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
