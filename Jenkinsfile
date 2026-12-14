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
      steps {
        container('kubectl') {
          sh '''
            # A second service on a fixed port; minikube tunnel exposes it on the Mac
            kubectl expose deployment web -n web --name=web-access --type=LoadBalancer \
              --port=8081 --target-port=80 --dry-run=client -o yaml | kubectl apply -f -

            curl -fsS --retry 5 --retry-delay 3 --retry-connrefused \
              http://web.web.svc.cluster.local -o live-page.html

            IP=""
            for i in 1 2 3 4 5 6; do
              IP=$(kubectl get svc web-access -n web -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
              [ -n "$IP" ] && break
              sleep 5
            done

            echo "=============================================="
            echo " Version $VERSION is deployed"
            echo " Open: http://localhost:8081"
            [ -n "$IP" ] || echo " Tunnel not detected. On your Mac run: minikube tunnel"
            echo "=============================================="
          '''
        }
        archiveArtifacts artifacts: 'live-page.html'
      }
    }
  }

  post {
    success { echo "Version ${env.VERSION} is live" }
    failure { echo "Deployment of version ${env.VERSION} failed" }
  }
}
