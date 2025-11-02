pipeline {
    agent none

    stages {
        stage('Checkout') {
            agent { label 'build-node' }
            steps {
                checkout scm
            }
        }

        stage('Build') {
            agent { label 'build-node' }
            steps {
                echo 'Building the Maven project...'
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            agent { label 'test-node' }
            steps {
                echo 'Running tests on test-node...'
                sh 'mvn -B test'
            }
        }

        stage('Archive Results') {
            agent { label 'build-node' }
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
            echo 'Pipeline execution complete.'
        }
    }
}
