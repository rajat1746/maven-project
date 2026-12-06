
pipeline {
    agent any

    stages {

        stage('SCM Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/rajat1746/maven-project.git'
            }
        }

        stage('Build with Maven') {
            steps {
                withMaven(jdk: 'JAVA_HOME', maven: 'MAVEN_HOME') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                sh '''
                    docker build -t rajatksingh/ethans954:latest .
                '''
            }
        }

        
stage('Push Docker Image') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'DockerHubCredentials',
                usernameVariable: 'rksingh86262@gmail.com',
                passwordVariable: 'Sampat@2024'
            )
        ]) {
            sh '''
                echo "$DOCKER_PASS" | docker login \
                    -u "$DOCKER_USER" --password-stdin

                docker push rajatksingh/ethans954:latest

                docker logout
            '''
        }
    }
}

    }
}
