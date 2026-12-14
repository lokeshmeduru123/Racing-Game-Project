pipeline {
  agent {
    kubernetes {
      yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins
  containers:
    - name: buildkit
      image: moby/buildkit:latest
      command: ["cat"]
      tty: true
      securityContext:
        privileged: true
    - name: kubectl
      image: alpine/k8s:1.35.3
      command: ["cat"]
      tty: true
'''
    }
  }

  parameters {
    string(name: 'ROLLBACK_VERSION', defaultValue: '',
           description: 'Leave empty to release a new version, or enter an old build number to redeploy it')
  }

  options { disableConcurrentBuilds() }

  environment {
    VERSION  = "${params.ROLLBACK_VERSION?.trim() ?: env.BUILD_NUMBER}"
    REGISTRY = 'registry.kube-system.svc.cluster.local'
  }

  stages {
    stage('Build and push image') {
      when { expression { !params.ROLLBACK_VERSION?.trim() } }
      steps {
        container('buildkit') {
          sh '''
            sed -i "s/__VERSION__/$VERSION/g" index.html
            buildctl-daemonless.sh build \
              --frontend dockerfile.v0 \
              --local context=. \
              --local dockerfile=. \
              --output type=image,name=$REGISTRY:80/web:$VERSION,push=true,registry.insecure=true
          '''
        }
      }
    }

    stage('Deploy') {
      steps {
        container('kubectl') {
          sh '''
            # The node cannot resolve cluster DNS names, so pull by the registry's IP
            REG_IP=$(getent hosts $REGISTRY | awk '{print $1}')
            if [ -z "$REG_IP" ]; then echo "Registry not found"; exit 1; fi

            MANIFEST=k8s/app.yaml
            [ -f "$MANIFEST" ] || MANIFEST=app.yaml

            sed "s|IMAGE_PLACEHOLDER|$REG_IP:80/web:$VERSION|" "$MANIFEST" | kubectl apply -f -
            kubectl rollout status deployment/web -n web --timeout=180s
          '''
        }
      }
    }
    stage('Access application') {
      agent { label 'mac' }
      options { skipDefaultCheckout() }
      steps {
        sh '''
          export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
          LOG="$HOME/jenkins-agent/web-url.log"

          pkill -f "minikube service web -n web" || true
          JENKINS_NODE_COOKIE=dontKillMe nohup minikube service web -n web --url > "$LOG" 2>&1 &

          URL=""
          for i in $(seq 1 30); do
            URL=$(grep -Eo 'http://127[.]0[.]0[.]1:[0-9]+' "$LOG" | head -1)
            [ -n "$URL" ] && break
            sleep 1
          done
          [ -n "$URL" ] || { cat "$LOG"; exit 1; }

          curl -fsS --retry 5 --retry-delay 2 --retry-connrefused "$URL" > /dev/null
          echo "Version $VERSION is deployed"
          echo "Open: $URL"
        '''
      }
    }

  post {
    success { echo "Version ${env.VERSION} is live" }
    failure { echo "Deployment of version ${env.VERSION} failed" }
  }
}
