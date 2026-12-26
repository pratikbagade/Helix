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
	
	stage('Deploy to EC2') {
 	    steps {
        	sh '''
            	   TAG=${BUILD_NUMBER} docker compose \
                     --env-file /opt/helix/.env \
                     -f /opt/helix/docker-compose.deploy.yml \
                     up -d --no-build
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

