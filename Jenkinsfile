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
                    mvn sonar:sonar \
                    -Dsonar.projectKey=hello-world-sonarqube
                    '''

                }

            }

        }



        stage('Deploy to Tomcat') {

            steps {

                sh '''

                sudo systemctl stop tomcat

                sudo rm -rf /opt/tomcat/webapps/hello*

                sudo cp target/hello.war /opt/tomcat/webapps/

                sudo systemctl start tomcat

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


stage('SonarQube Analysis') {

    steps {

        withSonarQubeEnv('SonarQube') {

            sh '''
            mvn sonar:sonar \
            -Dsonar.projectKey=hello-world-sonarqube \
            -Dsonar.projectName=hello-world-sonarqube
            '''

        }

    }
}

        }

    }

}
