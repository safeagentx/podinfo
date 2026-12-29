pipeline {
    agent any
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -f dockerfile.mine -t podinfo:$(git rev-parse --short HEAD) .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker run -d --name ci-test -p 8099:9898 podinfo:$(git rev-parse --short HEAD)'
                sh 'sleep 5s'
                sh 'curl --fail --retry 10 --retry-delay 2 --retry-all-errors http://localhost:8099/healthz'
            }
        }
    }
    post {
        always {
            sh 'docker rm -f ci-test || true'
        }
    }
}