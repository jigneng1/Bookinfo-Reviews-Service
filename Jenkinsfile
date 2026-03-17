def scmVars

pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    cloud.google.com/gke-nodepool: runner-pool
  tolerations:
    - key: "cloud.google.com/gke-provisioning"
      operator: "Equal"
      value: "spot"
      effect: "NoSchedule"
    - key: "cloud.google.com/gke-spot"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"

  volumes:
    - name: dependency-check-data
      persistentVolumeClaim:
        claimName: sca-cache-pvc
    - name: zap-wrk
      emptyDir: {}

  containers:
    - name: docker
      image: docker:20.10.3-dind
      command:
        - dockerd
        - --host=unix:///var/run/docker.sock
        - --host=tcp://0.0.0.0:2375
        - --storage-driver=overlay2
      tty: true
      securityContext:
        privileged: true

    - name: java
      image: gradle:6.0.1-jdk11
      command: ['cat']
      tty: true
      volumeMounts:
        - name: dependency-check-data
          mountPath: /home/jenkins/dependency-check-data

    - name: sonar-scanner
      image: sonarsource/sonar-scanner-cli:latest
      command: ['cat']
      tty: true

    - name: helm
      image: lachlanevenson/k8s-helm:v3.5.0
      command: ['cat']
      tty: true

    - name: deployer
      image: gcr.io/google.com/cloudsdktool/google-cloud-cli:469.0.0
      command: ['cat']
      tty: true

    - name: trivy
      image: aquasec/trivy:0.49.1
      command: ['cat']
      tty: true

    - name: kics
      image: checkmarx/kics:latest
      command: ['cat']
      tty: true

    - name: zap
      image: ghcr.io/zaproxy/zaproxy:stable
      command: ['cat']
      tty: true
      securityContext:
        runAsUser: 0
      volumeMounts:
        - name: zap-wrk
          mountPath: /zap/wrk
"""
        }
    }

    environment {
        ENV_NAME        = "${BRANCH_NAME == "main" ? "uat" : "${BRANCH_NAME}"}"
        HARBOR_REGISTRY = "registry-neng.stthi.com"
        HARBOR_PROJECT  = "bookinfo"
        IMAGE_NAME      = "reviews"

        HARBOR_CRED_ID  = "registry-bookinfo"

        GCP_PROJECT_ID  = "avid-streamer-489803-r2"
        GKE_CLUSTER     = "bookinfo-workshop"
        GKE_ZONE        = "asia-east1-a"
        GCP_CRED_ID     = "gke-sa-key-json"

        SONAR_HOST_URL  = "https://sast-neng.stthi.com"
        SONAR_CRED_ID   = "sonarqube-bookinfo-token"

        PROJECT_KEY     = "neng-bookinfo_reviews_6c798ad6-1395-45d3-87a6-11f51f846951"
        PROJECT_NAME    = "reviews"

        JAVA_HOME       = "/opt/java/openjdk"

        ZAP_TARGET_URL  = "http://bookinfo-${ENV_NAME}-reviews.bookinfo-${ENV_NAME}.svc.cluster.local:9080/reviews/1"
    }

    stages {

        stage('Checkout') {
            steps {
                script {
                    scmVars = git(
                        branch: "${BRANCH_NAME}",
                        credentialsId: 'neng-bookinfo-git-deploy-key',
                        url: 'git@gitlab.com:neng-bookinfo/reviews.git'
                    )
                }
            }
        }

        stage('Build - Gradle') {
            steps {
                container('java') {
                    sh '''
                        gradle clean build
                    '''
                }
            }
        }

        stage('Security Scanning (SAST & SCA & IaC)') {
            parallel {

                stage('SAST - SonarQube') {
                    steps {
                        container('java') {
                            withCredentials([
                                string(credentialsId: "${SONAR_CRED_ID}", variable: 'SONAR_TOKEN')
                            ]) {
                                sh '''
                                    ./gradlew sonar-scanner \
                                      -Dsonar.projectKey=${PROJECT_KEY} \
                                      -Dsonar.projectName=${PROJECT_NAME} \
                                      -Dsonar.sources=src/main/java \
                                      -Dsonar.java.binaries=build/classes \
                                      -Dsonar.exclusions=**/test/** \
                                      -Dsonar.host.url=${SONAR_HOST_URL} \
                                      -Dsonar.token=${SONAR_TOKEN} \
                                      -Dsonar.qualitygate.wait=true \
                                      -Dsonar.qualitygate.timeout=300
                                '''
                            }
                        }
                    }
                    post {
                        always {
                            echo "SonarQube result: ${SONAR_HOST_URL}/dashboard?id=${PROJECT_KEY}"
                        }
                    }
                }

                stage('SCA - Dependency Check') {
                    steps {
                        container('java') {
                            withCredentials([
                                string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')
                            ]) {
                                script {
                                    dependencyCheck(
                                        odcInstallation: "dependency-check",
                                        additionalArguments: """
                                            --data /home/jenkins/dependency-check-data
                                            --format XML
                                            --out .
                                            --nvdApiKey ${NVD_API_KEY}
                                            --noupdate
                                        """
                                    )

                                    dependencyCheckPublisher(
                                        pattern: 'dependency-check-report.xml'
                                    )
                                }
                            }
                        }
                    }
                }

                stage('IaC Scan - KICS') {
                    steps {
                        container('kics') {
                            sh '''
                                kics scan \
                                  --path ./k8s \
                                  --report-formats html \
                                  --output-path . \
                                  --output-name kics-report \
                                  --ignore-on-exit results \
                                  --no-progress
                            '''
                        }
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'kics-report.html',
                                             allowEmptyArchive: true
                        }
                    }
                }
            }
        }

        // stage('Build & Container Security Scan - Trivy & Push to Harbor') {
        //     steps {
        //         container('docker') {
        //             script {
        //                 def fullImageName = "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/${IMAGE_NAME}:${ENV_NAME}"

        //                 dockerImage = docker.build(fullImageName)
        //             }
        //         }

        //         container('trivy') {
        //             script {
        //                 def fullImageName = "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/${IMAGE_NAME}:${ENV_NAME}"

        //                 sh """
        //                     export DOCKER_HOST=tcp://localhost:2375

        //                     trivy image \
        //                       --severity HIGH,CRITICAL \
        //                       --format template \
        //                       --template "@/contrib/html.tpl" \
        //                       --output trivy-report.html \
        //                       --no-progress \
        //                       --exit-code 0 \
        //                       ${fullImageName}

        //                     trivy image \
        //                       --severity HIGH,CRITICAL \
        //                       --format table \
        //                       --no-progress \
        //                       ${fullImageName}
        //                 """
        //             }
        //         }

        //         container('docker') {
        //             script {
        //                 def fullImageName = "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/${IMAGE_NAME}:${ENV_NAME}"

        //                 docker.withRegistry(
        //                     "https://${HARBOR_REGISTRY}",
        //                     "${HARBOR_CRED_ID}"
        //                 ) {
        //                     dockerImage.push()
        //                 }
        //             }
        //         }
        //     }

        //     post {
        //         always {
        //             archiveArtifacts artifacts: 'trivy-report.html',
        //                              allowEmptyArchive: true
        //         }
        //     }
        // }

        // stage('Deploy to GKE') {
        //     steps {
        //         container('deployer') {
        //             withCredentials([
        //                 file(credentialsId: "${GCP_CRED_ID}", variable: 'GCP_KEY_FILE')
        //             ]) {
        //                 sh """
        //                     gcloud auth activate-service-account --key-file="$GCP_KEY_FILE"

        //                     gcloud container clusters get-credentials ${GKE_CLUSTER} \
        //                       --zone ${GKE_ZONE} \
        //                       --project ${GCP_PROJECT_ID}
        //                 """
        //             }
        //         }

        //         container('helm') {
        //             sh """
        //                 export USE_GKE_GCLOUD_AUTH_PLUGIN=True

        //                 helm upgrade bookinfo-${ENV_NAME}-reviews ./k8s/helm \
        //                   --namespace bookinfo-${ENV_NAME} \
        //                   -f ./k8s/helm-values/values-bookinfo-${ENV_NAME}-reviews.yaml \
        //                   --set image.repository=${HARBOR_REGISTRY}/${HARBOR_PROJECT}/${IMAGE_NAME} \
        //                   --set image.tag=${ENV_NAME} \
        //                   --set extraEnv.COMMIT_ID=${scmVars.GIT_COMMIT} \
        //                   --wait \
        //                   --atomic \
        //                   --timeout 5m
        //             """
        //         }
        //     }
        // }

        // stage('DAST - OWASP ZAP Baseline Scan') {
        //     steps {
        //         container('zap') {
        //             sh """
        //                 zap-baseline.py \
        //                   -t ${ZAP_TARGET_URL} \
        //                   -r zap-report.html \
        //                   -I \
        //                   -d

        //                 cp /zap/wrk/zap-report.html .
        //             """
        //         }
        //     }
        //     post {
        //         always {
        //             archiveArtifacts artifacts: 'zap-report.html',
        //                              allowEmptyArchive: true
        //         }
        //     }
        // }
    }

    post {
        success {
            echo "✅ Pipeline completed - Branch: ${env.BRANCH_NAME} | Env: ${env.ENV_NAME}"
        }

        failure {
            echo "❌ Pipeline failed - Branch: ${env.BRANCH_NAME} | Env: ${env.ENV_NAME}"
        }
    }
}