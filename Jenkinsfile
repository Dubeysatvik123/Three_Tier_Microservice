pipeline {
    agent any
    
    environment {
        clientRegistry = "repository.k8sengineers.com/apexrepo/client"
        booksRegistry = "repository.k8sengineers.com/apexrepo/books"
        mainRegistry = "repository.k8sengineers.com/apexrepo/main"
        registryCredential = 'NexusRepoLogin'
        cartRegistry = "https://repository.k8sengineers.com"
        BRANCH_NAME = "${env.GIT_BRANCH.replaceAll('origin/', '')}"
        IMAGE_TAG = "${BRANCH_NAME}-${BUILD_NUMBER}"
    }
    
    stages {
    
        stage('Build Angular Image') {
            when { 
                anyOf {
                    changeset "client/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                    branch pattern: "feature/.*", comparator: "REGEXP"
                    branch pattern: "release/.*", comparator: "REGEXP"
                }
            }
            steps {
                script {
                    dockerImage = docker.build(clientRegistry + ":${IMAGE_TAG}", "./client/")
                }
            }
        }
        
        stage('Deploy Angular Image') {
            when { 
                anyOf {
                    changeset "client/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                }
            }
            steps {
                script {
                    docker.withRegistry(cartRegistry, registryCredential) {
                        dockerImage.push("${IMAGE_TAG}")
                        if (BRANCH_NAME == 'main' || BRANCH_NAME == 'master') {
                            dockerImage.push('latest')
                        } else {
                            dockerImage.push("${BRANCH_NAME}-latest")
                        }
                    }
                }
            }
        }
        
        stage('Kubernetes Deploy Angular') {
            when { 
                anyOf {
                    changeset "client/*"
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                withCredentials([file(credentialsId: 'CartWheelKubeConfig1', variable: 'config')]) {
                    sh """
                        export KUBECONFIG=\${config}
                        pwd
                        NAMESPACE="kart"
                        if [ "${BRANCH_NAME}" != "main" ] && [ "${BRANCH_NAME}" != "master" ]; then
                            NAMESPACE="kart-${BRANCH_NAME}"
                        fi
                        helm upgrade kubekart-${BRANCH_NAME} kkartchart --install \
                            --set "kkartcharts-frontend.image.client.tag=${IMAGE_TAG}" \
                            --namespace \${NAMESPACE} \
                            --create-namespace
                    """
                }
            }
        }
        
        stage('Build books Image') {
            when { 
                anyOf {
                    changeset "javaapi/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                    branch pattern: "feature/.*", comparator: "REGEXP"
                    branch pattern: "release/.*", comparator: "REGEXP"
                }
            }
            steps {
                script {
                    dockerImage = docker.build(booksRegistry + ":${IMAGE_TAG}", "./javaapi/")
                }
            }
        }
        
        stage('Deploy books Image') {
            when { 
                anyOf {
                    changeset "javaapi/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                }
            }
            steps {
                script {
                    docker.withRegistry(cartRegistry, registryCredential) {
                        dockerImage.push("${IMAGE_TAG}")
                        if (BRANCH_NAME == 'main' || BRANCH_NAME == 'master') {
                            dockerImage.push('latest')
                        } else {
                            dockerImage.push("${BRANCH_NAME}-latest")
                        }
                    }
                }
            }
        }
        
        stage('Kubernetes books Deploy') {
            when { 
                anyOf {
                    changeset "javaapi/*"
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                withCredentials([file(credentialsId: 'CartWheelKubeConfig1', variable: 'config')]) {
                    sh """
                        export KUBECONFIG=\${config}
                        pwd
                        NAMESPACE="kart"
                        if [ "${BRANCH_NAME}" != "main" ] && [ "${BRANCH_NAME}" != "master" ]; then
                            NAMESPACE="kart-${BRANCH_NAME}"
                        fi
                        helm upgrade kubekart-${BRANCH_NAME} kkartchart --install \
                            --set "kkartcharts-backend.image.books.tag=${IMAGE_TAG}" \
                            --namespace \${NAMESPACE} \
                            --create-namespace
                    """
                }
            }
        }
        
        stage('Build Main Image') {
            when { 
                anyOf {
                    changeset "nodeapi/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                    branch pattern: "feature/.*", comparator: "REGEXP"
                    branch pattern: "release/.*", comparator: "REGEXP"
                }
            }
            steps {
                script {
                    sh "sed -i 's/localhost/emongo/g' nodeapi/config/keys.js"
                    dockerImage = docker.build(mainRegistry + ":${IMAGE_TAG}", "./nodeapi/")
                }
            }
        }
        
        stage('Deploy Main Image') {
            when { 
                anyOf {
                    changeset "nodeapi/*"
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                }
            }
            steps {
                script {
                    docker.withRegistry(cartRegistry, registryCredential) {
                        dockerImage.push("${IMAGE_TAG}")
                        if (BRANCH_NAME == 'main' || BRANCH_NAME == 'master') {
                            dockerImage.push('latest')
                        } else {
                            dockerImage.push("${BRANCH_NAME}-latest")
                        }
                    }
                }
            }
        }
        
        stage('Kubernetes Main Deploy') {
            when { 
                anyOf {
                    changeset "nodeapi/*"
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                withCredentials([file(credentialsId: 'CartWheelKubeConfig1', variable: 'config')]) {
                    sh """
                        export KUBECONFIG=\${config}
                        pwd
                        NAMESPACE="kart"
                        if [ "${BRANCH_NAME}" != "main" ] && [ "${BRANCH_NAME}" != "master" ]; then
                            NAMESPACE="kart-${BRANCH_NAME}"
                        fi
                        helm upgrade kubekart-${BRANCH_NAME} kkartchart --install \
                            --set "kkartcharts-backend.image.main.tag=${IMAGE_TAG}" \
                            --namespace \${NAMESPACE} \
                            --create-namespace
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo "Pipeline completed successfully for branch: ${BRANCH_NAME}"
        }
        failure {
            echo "Pipeline failed for branch: ${BRANCH_NAME}"
        }
        cleanup {
            cleanWs()
        }
    }
}
