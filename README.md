# Hello World Java Web Application - CI/CD Pipeline with Jenkins, SonarQube & Tomcat

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for deploying a Java web application using Jenkins automation.

The pipeline automatically fetches source code from GitHub, builds a WAR package using Maven, performs static code analysis using SonarQube, and deploys the application to an Apache Tomcat server.

## Architecture

```
Developer
    |
    | Push Code
    ↓
GitHub Repository
    |
    | Webhook / Manual Trigger
    ↓
Jenkins CI/CD Server
    |
    |---- Maven Build
    |
    |---- SonarQube Code Quality Analysis
    |
    |---- Deploy WAR
    ↓
Apache Tomcat Server
    |
    ↓
Running Java Web Application
```

## Technologies Used

- Java 21
- Maven
- Jenkins
- SonarQube
- PostgreSQL
- Apache Tomcat
- GitHub
- Linux (Ubuntu)

## Project Workflow

### 1. Source Code Management

- Application source code is stored in GitHub.
- Jenkins pulls the latest code from the main branch.

Repository:

```
https://github.com/Abhijith-Hemanth/hello-world-sonarqube.git
```

---

### 2. Build Stage

Jenkins uses Maven to compile the application and generate a WAR package.

Command:

```bash
mvn clean package
```

Output:

```
target/hello.war
```

---

### 3. Code Quality Analysis

The project is analyzed using SonarQube during the pipeline execution.

SonarQube checks:

- Code quality
- Bugs
- Vulnerabilities
- Code smells
- Maintainability issues

Command:

```bash
mvn sonar:sonar
```

---

### 4. Deployment Stage

After successful analysis, Jenkins automatically deploys the generated WAR file to Apache Tomcat.

Deployment steps:

```bash
Stop Tomcat

Remove old deployment

Copy new WAR file

Start Tomcat
```

Application deployment location:

```
/opt/tomcat/webapps/hello.war
```

Application URL:

```
http://<server-public-ip>:8081/hello
```

---

# Jenkins Pipeline Stages

## Stage 1: Checkout Code

Jenkins clones the source code from GitHub.

## Stage 2: Build WAR

Maven builds the Java application.

## Stage 3: SonarQube Analysis

Static code analysis is performed using SonarQube.

## Stage 4: Deploy to Tomcat

The WAR file is automatically deployed to Tomcat.

---

# Jenkinsfile

Pipeline stages:

```groovy
pipeline {

    agent any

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
                sudo /opt/tomcat/bin/shutdown.sh || true
                sleep 10
                sudo rm -rf /opt/tomcat/webapps/hello*
                sudo cp target/hello.war /opt/tomcat/webapps/
                sudo /opt/tomcat/bin/startup.sh
                '''
            }
        }
    }
}
```

---

# Key Learnings

- Created a complete CI/CD pipeline using Jenkins.
- Automated Java application build process using Maven.
- Integrated SonarQube for continuous code quality analysis.
- Automated WAR deployment to Apache Tomcat.
- Worked with Linux server administration and automation.

---

## Author

**Abhijith Hemanth**

B.Tech Computer Science Engineering  
Specialization: Cybersecurity, Blockchain Technology and IoT
