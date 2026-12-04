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
        stage('Kubernetes Deploy') {
            when { environment name: 'DEPLOY_TO_K8S', value: 'true' }
            steps {
                sh '''
                    kubectl create deployment teedy --image=teedy:local --port=8080 --dry-run=client -o yaml | kubectl apply -f -
                    kubectl expose deployment teedy --type=NodePort --port=8080 --dry-run=client -o yaml | kubectl apply -f -
                    kubectl rollout status deployment/teedy --timeout=120s
                '''
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: '**/target/*.jar, **/target/site/**', allowEmptyArchive: true
        }
    }
}
