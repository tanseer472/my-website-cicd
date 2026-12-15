pipeline {
    agent any

    environment {
        REPO_URL = 'https://github.com/tanseer472/my-website-cicd.git'
        BRANCH_NAME = 'main'
        SONAR_URL = 'http://13.239.39.143:9000'
        APP_IMAGE = 'my-website-image'
        CONTAINER_NAME = 'my-site'
        DEPLOY_HOST = 'ubuntu@13.239.39.143'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${BRANCH_NAME}", url: "${REPO_URL}"
            }
        }

 stage('SonarQube Scan') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        docker run --rm \
                          -v "$(pwd):/usr/src" \
                          sonarsource/sonar-scanner-cli \
                          -Dsonar.host.url="${SONAR_URL}" \
                          -Dsonar.projectKey=my-website \
                          -Dsonar.projectName=my-website \
                          -Dsonar.token="${SONAR_TOKEN}" \
                          -Dsonar.inclusions="Dockerfile,index.html" \
                          -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/*.css,**/*.scss,**/*.less" \
                          -Dsonar.javascript.exclusions="**/*" \
                          -Dsonar.typescript.exclusions="**/*" \
                          -Dsonar.css.exclusions="**/*" \
                          -Dsonar.scm.disabled=true
                    '''
                }
            }
        }
        stage('Deploy to Port 80') {
            steps {
                sshagent(['docker-server-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${DEPLOY_HOST} '
                            mkdir -p ~/cicd-work/my-website-cicd &&
                            cd ~/cicd-work/my-website-cicd &&
                            if [ -d .git ]; then
                                git pull origin ${BRANCH_NAME}
                            else
                                git clone -b ${BRANCH_NAME} ${REPO_URL} .
                            fi &&
                            docker build -t ${APP_IMAGE} . &&
                            docker rm -f ${CONTAINER_NAME} 2>/dev/null || true &&
                            docker run -d -p 80:80 --name ${CONTAINER_NAME} ${APP_IMAGE}
                        '
                    """
                }
            }
        }
    }
}
