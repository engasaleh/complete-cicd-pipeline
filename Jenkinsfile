pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh './mvnw test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        sh '''
                            echo "Checking SonarQube authentication..."

                            curl -s -u "$SONAR_TOKEN:" \
                                http://localhost:9000/api/authentication/validate

                            echo ""

                            echo "Running SonarQube analysis..."

                            ./mvnw sonar:sonar \
                                -Dsonar.projectKey=cicd-demo \
                                -Dsonar.host.url=http://localhost:9000 \
                                -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    echo "Building Docker image..."

                    docker build \
                        -t cicd-demo:${BUILD_NUMBER} \
                        -t cicd-demo:latest \
                        .

                    echo "Docker image built successfully!"
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    echo "Scanning Docker image with Trivy..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        cicd-demo:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
