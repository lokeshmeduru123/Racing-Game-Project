pipeline {
    agent any

    parameters {
        string(name: 'IMAGE', defaultValue: 'nginx:1.27', description: 'Image to deploy')
    }

    environment {
        MANIFEST   = 'web.yaml'   // path to your manifest in the repo
        LOCAL_PORT = '8081'       // Jenkins itself usually uses 8080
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

        stage('Deploy') {
            steps {
                sh '''
                    kubectl create namespace web --dry-run=client -o yaml | kubectl apply -f -
                    sed "s|IMAGE_PLACEHOLDER|${IMAGE}|" "$MANIFEST" | kubectl apply -f -
                    kubectl -n web rollout status deployment/web --timeout=120s
                '''
            }
        }

        stage('Expose and test') {
            steps {
                sh '''
                    # stop the forward left over from the previous build
                    pkill -f "[k]ubectl.*port-forward.*svc/web" || true

                    # JENKINS_NODE_COOKIE keeps it running after the build ends
                    JENKINS_NODE_COOKIE=dontKillMe nohup kubectl -n web port-forward \
                        --address 0.0.0.0 svc/web "${LOCAL_PORT}:80" > port-forward.log 2>&1 &

                    curl --fail --retry 10 --retry-delay 2 --retry-connrefused \
                        "http://localhost:${LOCAL_PORT}/" || { cat port-forward.log; exit 1; }
                '''
            }
        }
    }

    post {
        success {
            echo "App is available on port ${env.LOCAL_PORT} of the Jenkins machine"
        }
        failure {
            sh 'kubectl -n web get pods,svc || true'
        }
    }
}