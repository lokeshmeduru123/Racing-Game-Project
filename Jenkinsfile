pipeline {
    agent any

    parameters {
        string(name: 'IMAGE', defaultValue: 'nginx:1.27', description: 'Image to deploy')
    }

    environment {
        MANIFEST = 'web.yaml'   // path to your manifest in the repo
    }

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Get kubectl') {
            steps {
                sh '''
                    VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
                    curl -fsSLo kubectl "https://dl.k8s.io/release/${VERSION}/bin/linux/$(dpkg --print-architecture)/kubectl"
                    chmod +x kubectl
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    sed "s|IMAGE_PLACEHOLDER|${IMAGE}|" "$MANIFEST" | ./kubectl apply -f -
                    ./kubectl -n web rollout status deployment/web --timeout=120s
                '''
            }
        }

        stage('Test') {
            steps {
                // in-cluster DNS: <service>.<namespace>.svc.cluster.local
                sh 'curl --fail --retry 10 --retry-delay 2 --retry-connrefused http://web.web.svc.cluster.local/'
            }
        }
    }

    post {
        failure {
            sh './kubectl -n web get pods,svc || true'
        }
    }
}