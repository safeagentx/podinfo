pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'docker build -f dockerfile.mine -t podinfo:jenkins .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker run -d --name ci-test -p 8099:9898 podinfo:jenkins'
                sh 'sleep 5s'
                sh 'curl --fail http://localhost:8099/healthz'
            }
        }
    }
    post {
        always {
            sh 'docker rm -f ci-test || true'
        }
    }
}