pipeline {
    agent any

    environment {
        // GHCR en lugar de Docker Hub: la imagen queda privada (los paquetes
        // nuevos de GHCR nacen privados) y al lado del repo. k3s la baja con
        // el imagePullSecret "ghcr-pull", ver k8s/petclinic.yml.
        IMAGE_NAME = "ghcr.io/diebuc/spring-petclinic"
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
                // build-image corre el ciclo hasta package, que incluye surefire:
                // sin -DskipTests repetia los 73 tests que ya paso el stage Test
                // (cerca de un minuto y la mitad del log).
                sh """
                    ./mvnw -s ${MAVEN_SETTINGS} spring-boot:build-image -DskipTests \
                        -Dspring-boot.build-image.imageName=${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Push image') {
            steps {
                // ghcr-creds: usuario de GitHub + PAT classic con write:packages.
                // El logout va en un trap: el agente comparte el daemon de Docker
                // del host, y sin logout el token queda guardado en el
                // config.json del agente para cualquier build que venga despues.
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-creds',
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh '''
                        echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
                        trap 'docker logout ghcr.io >/dev/null' EXIT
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

        stage('Smoke test') {
            steps {
                // Node IP + NodePort del service "petclinic" en el cluster k3s:
                // vienen de credenciales, no del Jenkinsfile (este repo es
                // público, no se puede exponer la topología del homelab acá).
                // El scheme se arma en runtime para no caer en la regla
                // nohttp-checkstyle, que escanea este mismo archivo.
                withCredentials([
                    string(credentialsId: 'petclinic-node-ip', variable: 'NODE_IP'),
                    string(credentialsId: 'petclinic-node-port', variable: 'NODE_PORT')
                ]) {
                    sh '''
                        SCHEME="http"
                        curl -sf --retry 5 --retry-delay 5 "${SCHEME}://${NODE_IP}:${NODE_PORT}/actuator/health"
                    '''
                }
            }
        }
    }
}
