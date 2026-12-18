pipeline {
    agent any

    options {
        skipDefaultCheckout(true)      // we check out the code ourselves in stage 1
        disableConcurrentBuilds()      // one build at a time
    }

    environment {
        // ---- CHANGE THESE TWO LINES ----
        DOCKERHUB_USER = 'your-dockerhub-username'
        GITHUB_REPO    = 'github.com/your-github-username/kubernetes-demo.git'
        // --------------------------------
        IMAGE_TAG      = "v${env.BUILD_NUMBER}"
        FRONTEND_IMAGE = "${DOCKERHUB_USER}/shoplite-frontend"
        BACKEND_IMAGE  = "${DOCKERHUB_USER}/shoplite-backend"
        ADMIN_IMAGE    = "${DOCKERHUB_USER}/shoplite-admin"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
                script {
                    // Jenkins' own manifest commits end with [skip ci].
                    // If the newest commit is one of those, do nothing.
                    def lastMsg = sh(script: 'git log -1 --pretty=%B',
                                     returnStdout: true).trim()
                    if (lastMsg.contains('[skip ci]')) {
                        env.SKIP_BUILD = 'true'
                        currentBuild.result = 'NOT_BUILT'
                        echo 'Latest commit was made by Jenkins. Skipping.'
                    }
                }
            }
        }

        stage('Build Docker Images') {
            when { expression { env.SKIP_BUILD != 'true' } }
            steps {
                sh '''
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG}  ./backend
                    docker build -t ${ADMIN_IMAGE}:${IMAGE_TAG}    ./admin
                '''
            }
        }

        stage('Push Images to Docker Hub') {
            when { expression { env.SKIP_BUILD != 'true' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${ADMIN_IMAGE}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Update Kubernetes Manifests') {
            when { expression { env.SKIP_BUILD != 'true' } }
            steps {
                sh '''
                    for APP in frontend backend admin; do
                        NEW_IMAGE="${DOCKERHUB_USER}/shoplite-${APP}:${IMAGE_TAG}"
                        sed -i "s|image: .*shoplite-${APP}:.*|image: ${NEW_IMAGE}|" \
                            kubernetes/${APP}-deployment.yaml
                    done

                    echo "New image lines:"
                    grep -H "image:" kubernetes/*-deployment.yaml
                '''
            }
        }

        stage('Commit & Push Manifests') {
            when { expression { env.SKIP_BUILD != 'true' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds',
                                                  usernameVariable: 'GH_USER',
                                                  passwordVariable: 'GH_TOKEN')]) {
                    sh '''
                        git config user.name  "jenkins-ci"
                        git config user.email "jenkins-ci@example.com"

                        git add kubernetes/frontend-deployment.yaml \
                                kubernetes/backend-deployment.yaml \
                                kubernetes/admin-deployment.yaml
                        git commit -m "ci: deploy images ${IMAGE_TAG} [skip ci]"

                        git push https://${GH_USER}:${GH_TOKEN}@${GITHUB_REPO} HEAD:main
                    '''
                }
            }
        }
    }

    post {
        always {
            // log out and delete this build's images so the disk doesn't fill up
            sh '''
                docker logout || true
                docker rmi ${FRONTEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:${IMAGE_TAG} \
                           ${ADMIN_IMAGE}:${IMAGE_TAG} || true
            '''
        }
        success {
            echo "Pushed images with tag ${IMAGE_TAG}. Argo CD will deploy them."
        }
    }
}
