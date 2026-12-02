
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
                        sh 'mvn package sonar:sonar'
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
