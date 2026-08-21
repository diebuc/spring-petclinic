pipeline {
    agent any

    environment {
        IMAGE_NAME = "diebuc/spring-petclinic"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        DEPLOYMENT = "petclinic"
        CONTAINER  = "workload"
        // Provisto por jenkins-lab (montado en el container de Jenkins),
        // no vive en este repo: el nohttp-checkstyle de este proyecto
        // escanea todo el workspace buscando URLs http:// planas, y la
        // del mirror de Nexus (LAN interna, sin TLS) cae en esa regla si
        // el archivo forma parte del checkout.
        MAVEN_SETTINGS = "/etc/maven-settings/nexus-settings.xml"
    }

    stages {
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
}
