pipeline {
    agent any
    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'mvn -B clean package -DskipTests' }
        }
        stage('PMD Check') {
            steps { sh 'mvn pmd:pmd pmd:cpd' }
        }
        stage('Test') {
            steps { sh 'mvn test' }
            post { always { junit '**/target/surefire-reports/*.xml' } }
        }
        stage('JavaDoc') {
            steps { sh 'mvn javadoc:jar' }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: '**/target/*.jar, **/target/site/**', allowEmptyArchive: true
        }
    }
}
