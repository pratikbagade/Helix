pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        IMAGE_NAME = 'helixhealth/helixemr'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn -B -ntp clean verify'
            }
        }

        stage('Verify WAR') {
            steps {
                sh 'ls -lh webapp/target/*.war'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      --target runtime \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: '**/target/surefire-reports/*.xml'

            archiveArtifacts allowEmptyArchive: true,
                artifacts: 'webapp/target/*.war'
        }
    }
}

