FROM jenkins/jenkins:lts-jdk21

# Pre-install plugins so they are baked into the image
COPY --chown=jenkins:jenkins plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt