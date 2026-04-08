// pipeline{
//     agent any
//     tools{
//         jdk 'jdk'
//         nodejs 'node17'
//     }
//     environment {
//         SCANNER_HOME=tool 'sonar-scanner'
//     }
//     stages {
//         stage('clean workspace'){
//             steps{
//                 cleanWs()
//             }
//         }
//         stage('Checkout from Git'){
//             steps{
//                 git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/Aseemakram19/starbucks-kubernetes.git'
//             }
//         }
//         stage("Sonarqube Analysis "){
//             steps{
//                 withSonarQubeEnv('SonarQube') {
//                     sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=starbucks \
//                     -Dsonar.projectKey=starbucks '''
//                 }
//             }
//         }
//         stage("quality gate"){
//            steps {
//                 script {
//                     waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token' 
//                 }
//             } 
//         }
//         stage('Install Dependencies') {
//             steps {
//                 sh "npm install"
//             }
//         }        
//         stage('TRIVY FS SCAN') {
//             steps {
//                 sh "trivy fs . > trivyfs.txt"
//             }
//         }
//         stage("Docker Build & Push"){
//             steps{
//                 script{
//                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){   
//                        sh "docker build -t starbucks ."
//                        sh "docker tag starbucks aseemakram19/starbucks:latest "
//                        sh "docker push aseemakram19/starbucks:latest "
//                     }
//                 }
//             }
//         }
//         stage("TRIVY"){
//             steps{
//                 sh "trivy image aseemakram19/starbucks:latest > trivyimage.txt" 
//             }
//         }
//         stage('App Deploy to Docker container'){
//             steps{
//                 sh 'docker run -d --name starbucks -p 3000:3000 aseemakram19/starbucks:latest'
//             }
//         }

//     }
//     post {
//     always {
//         script {
//             def buildStatus = currentBuild.currentResult
//             def buildUser = currentBuild.getBuildCauses('hudson.model.Cause$UserIdCause')[0]?.userId ?: 'Github User'
            
//             emailext (
//                 subject: "Pipeline ${buildStatus}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
//                 body: """
//                     <p>This is a Jenkins starbucks CICD pipeline status.</p>
//                     <p>Project: ${env.JOB_NAME}</p>
//                     <p>Build Number: ${env.BUILD_NUMBER}</p>
//                     <p>Build Status: ${buildStatus}</p>
//                     <p>Started by: ${buildUser}</p>
//                     <p>Build URL: <a href="${env.BUILD_URL}">${env.BUILD_URL}</a></p>
//                 """,
//                 to: 'mohdaseemakram19@gmail.com',
//                 from: 'mohdaseemakram19@gmail.com',
//                 replyTo: 'mohdaseemakram19@gmail.com',
//                 mimeType: 'text/html',
//                 attachmentsPattern: 'trivyfs.txt,trivyimage.txt'
//             )
//            }
//        }

//     }

// }


pipeline {
    agent any

    tools {
        jdk 'jdk'
        nodejs 'node17'
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from GitHub') {
            steps {
                git branch: 'main',
                    credentialsId: 'Suhasreddy256',
                    url: 'https://github.com/Suhasreddy256/Starbugs_clone-.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    $SCANNER_HOME/bin/sonar-scanner \
                    -Dsonar.projectName=starbucks \
                    -Dsonar.projectKey=starbucks
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('TRIVY FS SCAN') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker') {

                        // Build image
                        sh 'docker build -t starbucks .'

                        // Tag image
                        sh 'docker tag starbucks suhasreddy277/starbucks:latest'

                        // Push to Docker Hub
                        sh 'docker push suhasreddy277/starbucks:latest'
                    }
                }
            }
        }

        stage('TRIVY IMAGE SCAN') {
            steps {
                sh 'trivy image suhasreddy277/starbucks:latest > trivyimage.txt'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f starbucks || true
                docker run -d --name starbucks -p 3000:3000 suhasreddy277/starbucks:latest
                '''
            }
        }
    }
}

