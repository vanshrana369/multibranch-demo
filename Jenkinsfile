pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "vr369/multibranch-demo"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Build') {
            steps {
                echo "Building project..."
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
            }
        }

        stage('Package') {
            steps {
                echo "Packaging..."
            }
        }

        stage('Post Actions') {
            steps {
                echo "Build complete for branch: ${env.BRANCH_NAME}"
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully for ${env.BRANCH_NAME}!"
        }
        failure {
            echo "Pipeline failed for ${env.BRANCH_NAME}!"
        }
    }
}
