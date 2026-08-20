pipeline {
    agent any

    environment {
        IMAGE_NAME = "diebuc/spring-petclinic"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        DEPLOYMENT = "petclinic"
        CONTAINER  = "workload"
        // Fuera del checkout a proposito: el nohttp-checkstyle del repo
        // escanea todos los archivos del workspace buscando URLs http://
        // planas, y la del mirror de Nexus (LAN interna, sin TLS) cae en
        // esa regla si el settings.xml vive dentro del arbol del repo.
        MAVEN_SETTINGS = "/tmp/nexus-settings-${env.BUILD_NUMBER}.xml"
    }

    stages {
        stage('Prep Maven settings') {
            steps {
                writeFile file: env.MAVEN_SETTINGS, text: '''<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0
                              https://maven.apache.org/xsd/settings-1.2.0.xsd">
  <mirrors>
    <mirror>
      <id>homelab-nexus</id>
      <mirrorOf>*</mirrorOf>
      <url>http://192.168.1.152:8081/repository/maven-public/</url>
    </mirror>
  </mirrors>
</settings>
'''
            }
        }

        stage('Test') {
            steps {
                sh './mvnw -s ${MAVEN_SETTINGS} test'
            }
        }

        stage('Build image') {
            steps {
                sh """
                    ./mvnw -s ${MAVEN_SETTINGS} spring-boot:build-image \
                        -Dspring-boot.build-image.imageName=${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Push image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([file(credentialsId: 'k3s-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl set image deployment/${DEPLOYMENT} ${CONTAINER}=${IMAGE_NAME}:${IMAGE_TAG}
                        kubectl rollout status deployment/${DEPLOYMENT}
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -f ${MAVEN_SETTINGS}'
        }
    }
}
