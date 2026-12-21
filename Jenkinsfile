pipeline {

    agent any


    tools {

        maven 'Maven'

        jdk 'Java21'

    }


    stages {


        stage('Checkout Code') {

            steps {

                git branch: 'main',
                    url: 'https://github.com/Abhijith-Hemanth/hello-world-sonarqube.git'

            }

        }



        stage('Build WAR') {

            steps {

                sh 'mvn clean package'

            }

        }



        stage('SonarQube Analysis') {

            steps {

                withSonarQubeEnv('SonarQube') {

                    sh '''
                    mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                    -Dsonar.projectKey=hello-world-sonarqube \
                    -Dsonar.projectName=hello-world-sonarqube
                    '''

                }

            }

        }



        stage('Deploy to Tomcat') {

            steps {

                sh '''

                sudo /opt/tomcat/bin/shutdown.sh || true

                sleep 10

                sudo rm -rf /opt/tomcat/webapps/hello*

                sudo cp target/hello.war /opt/tomcat/webapps/

                sudo /opt/tomcat/bin/startup.sh

                sleep 20

                curl -I http://localhost:8080/hello

                '''

            }

        }


    }


    post {

        success {

            echo 'Application deployed successfully'

        }

        failure {

            echo 'Pipeline failed'

        }

    }

}
