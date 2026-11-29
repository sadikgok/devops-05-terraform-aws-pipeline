pipeline {
     agent any

    tools {
        jdk 'Java21'
        nodejs 'NodeJS24'
    }

    environment {
          APP_NAME = "devops-05-terraform-aws-pipeline"
          RELEASE = "1.0.${env.BUILD_NUMBER}"
          DOCKER_USER = "sadikgok"
          //DOCKER_PASS = 'ID_TOKEN_DOCKER'
          IMAGE_NAME = "${DOCKER_USER}/${APP_NAME}"
          IMAGE_TAG  = "${RELEASE}"
          //SCANNER_HOME = tool "SonarScanner"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('SCM GitHub') {
            steps {
                checkout scmGit(branches: [[name: '*/master']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/mimaraslan/devops-05-terraform-aws-pipeline']])
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    if (isUnix()) {  // Linux veya MacOS bir ortamda çalışıyorsanız, sh komutunu kullanarak npm install yapabilirsiniz
                        sh "npm install"
                    } else {
                        bat "npm install" // Windows ortamında çalışıyorsanız, bat komutunu kullanarak npm install yapabilirsiniz
                    }
                }
            }
        }


// OK

        stage('SonarQube Scan') {
    steps {
        script {
            def scannerHome = tool 'SonarScanner'
            withSonarQubeEnv('SonarQube') {
                withCredentials([string(credentialsId: 'SonarTokenForJenkins', variable: 'SONAR_TOKEN')]) {
                    sh """
                    ${scannerHome}/bin/sonar-scanner \
                    -Dsonar.projectKey=devops-05-terraform-aws-pipeline \
                    -Dsonar.projectName=devops-05-terraform-aws-pipeline \
                    -Dsonar.sources=. \
                    -Dsonar.exclusions=**/node_modules/** \
                    -Dsonar.token=${SONAR_TOKEN}
                    """
                }
            }
        }
    }
}




// OK
    stage('Quality Gate') {
        steps {
            script {
                timeout(time: 5, unit: 'MINUTES') {
                    def qualityGate = waitForQualityGate()

                    if (qualityGate.status != 'OK') {
                        error "Quality Gate failed: ${qualityGate.status}"
                    }
                }
            }
        }
    }



// OK

    stage("Trivy FS Scan") {
            steps {
                script {
                     sh "trivy fs . > trivyfs.txt"
                }
            }
        }




// OK

     stage('Docker Image Clean') {
            steps {
                script {
                    if (isUnix()) {
                        sh "docker image prune -f"
                        //  sh "docker system prune -af || true"
                    } else {
                        bat "docker image prune -f"
                      //  bat "docker system prune -af || true"
                    }
                }
            }
        }



// OK

    stage('Docker Build & Push') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh '''
                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                docker build -t "$DOCKER_USER/my-app:${BUILD_NUMBER}" .
                docker push "$DOCKER_USER/my-app:${BUILD_NUMBER}"
            '''
        }
    }
}




// OK
/*
        stage("Trivy Image Scan"){
            steps{
                sh "trivy image devops-05-terraform-aws-pipeline:latest > trivyimage.txt"
            }
        }
*/



        // stage('Deploy to Kubernetes'){
        //     steps{
        //         script{
        //             dir('kubernetes') {
        //               withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'IdKubernetes', namespace: '', restrictKubeConfigAccess: false, serverUrl: '') {
        //                   //sh 'kubectl delete --all pods'
        //                   sh 'kubectl apply -f deployment.yml'
        //                   sh 'kubectl apply -f service.yml'
        //               }
        //             }
        //         }
        //     }
        // }





/*

        stage('Cleanup Old Docker Images') {
            steps {
                script {
                    if (isUnix()) {
                        // Bu repo için tüm image’leri al, tarihe göre sırala, son 3 hariç sil
                        sh """
                            docker images "${env.IMAGE_NAME}" --format "{{.Repository}}:{{.Tag}} {{.CreatedAt}}" \\
                            | sort -r -k2 \\
                            | tail -n +4 \\
                            | awk '{print \$1}' \\
                            | xargs -r docker rmi -f
                        """

                    } else {
                        bat """
                             for /f "skip=3 tokens=1" %%i in ('docker images ${env.IMAGE_NAME} --format "{{.Repository}}:{{.Tag}}" ^| sort') do docker rmi -f %%i
                        """
                    }
                }
            }
        }



        stage("Trigger GitOps ArgoCD Pipeline") {
            steps {
                script {
                    sh "curl -v -k --user mimaraslan:${JENKINS_API_TOKEN} -X POST -H 'cache-control: no-cache' -H 'content-type: application/x-www-form-urlencoded' --data 'IMAGE_TAG=${IMAGE_TAG}' 'ec2-100-49-167-117.compute-1.amazonaws.com:8080/job/devops_004_pipeline_gitops/buildWithParameters?token=GITOPS_TRIGGER_START'"
                }
            }
        }

*/

/*
        stage('Clean to Trivy Cache') {
            steps {
                sh '''
                echo "Cleaning Trivy cache..."
                trivy clean --all || true
                '''
            }
        }
        */

    }




    post {
     always {
        emailext attachLog: true,
            subject: "'${currentBuild.result}'",
            body: "Project: ${env.JOB_NAME}<br/>" +
                "Build Number: ${env.BUILD_NUMBER}<br/>" +
                "URL: ${env.BUILD_URL}<br/>",
            to: 'sadik.gok@gmail.com',
            attachmentsPattern: 'trivyfs.txt,trivyimage.txt'
        }
    }



}
