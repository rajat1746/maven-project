
pipeline {
    agent any

    stages {

        stage('SCM Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/rajat1746/maven-project.git'
            }
        }

        stage('Build + SonarQube Analysis') {
    steps {
        withMaven(jdk: 'JAVA_HOME', maven: 'MAVEN_HOME') {
            withSonarQubeEnv('SonarQube') {
                sh '''
                    mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar
                '''
            }
        }
    }
}
        // stage('Deploy code on Tomcat') {
        //     steps {
        //         sh '''
        //             echo "Checking WAR file..."
        //             ls -lh webapp/target/webapp.war

        //             echo "Copying WAR to Tomcat..."
        //             cp webapp/target/webapp.war /opt/tomcat/webapps/

        //             echo "Checking deployment..."
        //             ls -lh /opt/tomcat/webapps/webapp.war
        //         '''
        //     }
        // }

    }
}
