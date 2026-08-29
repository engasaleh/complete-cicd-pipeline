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
                            echo "Checking SonarQube connection..."

                            curl -s -u "$SONAR_TOKEN:" \
                                http://localhost:9000/api/authentication/validate

                            echo ""

                            echo "Running SonarQube analysis..."

                            ./mvnw clean verify sonar:sonar \
                                -Dsonar.projectKey=cicd-demo \
                                -Dsonar.host.url=http://localhost:9000 \
                                -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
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
                            echo "Checking SonarQube connection..."

                            curl -s -u "$SONAR_TOKEN:" \
                                http://localhost:9000/api/authentication/validate

                            echo ""

                            echo "Running SonarQube analysis..."

                            ./mvnw clean verify sonar:sonar \
                                -Dsonar.projectKey=cicd-demo \
                                -Dsonar.host.url=http://localhost:9000 \
                                -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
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
}}
