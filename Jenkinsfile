pipeline {
    agent any

    tools {
        maven 'Maven'   // Use the Maven tool configured in Jenkins
        jdk 'Java-17'   // Ensure Java 17 is installed/configured
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/KrishTanna28/hello-java.git' 
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
