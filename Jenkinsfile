pipeline {

    agent any 

    tools {
        nodejs "node22"
    }

    environment {
        PATH = "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
    }

    stages {

        stage("Checkout Code") {
            steps {
                git branch: 'main', url: 'https://github.com/Nikhil00-7/aws-eks-microservices-terraform.git'
            }
        }

        stage("Install Dependencies") {
            steps {
                script {
                    def services = ['user', 'ride', 'captain', 'gateway']
                    for (service in services) {
                        dir(service) {
                            sh 'npm install'
                        }
                    }
                }
            }
        }

        stage("Build Services") {
            steps {
                script {
                    def services = ['user', 'ride', 'captain', 'gateway']
                    for (service in services) {
                        dir(service) {
                            sh 'npm run build || echo "No build script"'
                        }
                    }
                }
            }
        }

        stage("Run Tests") {
            steps {
                script {
                    def services = ['user', 'ride', 'captain']
                    for (service in services) {
                        dir(service) {
                            sh 'npm test'
                        }
                    }
                }
            }
        }

        stage("Create Artifact") {
            steps {
                script {
                    def services = ['user', 'ride', 'captain', 'gateway']
                    for (service in services) {
                        dir(service) {
                            sh "zip -r ${service}.zip ."
                        }
                    }
                }
            }
        }

        stage("Archive Artifact") {
            steps {
                archiveArtifacts artifacts: '**/*.zip', fingerprint: true
            }
        }


        stage("Build Docker Image") {
            steps {
                script {
                    def services = ['user', 'ride', 'captain', 'gateway']
                    for (service in services) {
                        dir(service) {
                            sh "docker build -t docdon0007/${service}:${env.BUILD_NUMBER} ."
                        }
                    }
                }
            }
        }


        stage("Push to ECR") {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-creds',
                    accessKeyVariable: 'aws-access-key',
                    secretKeyVariable: 'aws-secret-key'
                ]]) {

                    script {
                        def services = ['user', 'ride', 'captain', 'gateway']
                        def region = "us-east-1"
                        def accountId = "YOUR_AWS_ACCOUNT_ID"

                        sh """
                        aws ecr get-login-password --region ${region} | docker login --username AWS --password-stdin ${accountId}.dkr.ecr.${region}.amazonaws.com
                        """

                        for (service in services) {
                            sh """
                            docker tag docdon0007/${service}:${BUILD_NUMBER} ${accountId}.dkr.ecr.${region}.amazonaws.com/${service}:${BUILD_NUMBER}
                            docker push ${accountId}.dkr.ecr.${region}.amazonaws.com/${service}:${BUILD_NUMBER}
                            """
                        }
                    }
                }
            }
        }

        stage("Terraform Init") {
            steps {
                dir("Terraform") {
                    sh "terraform init"
                }
            }
        }

        stage("Terraform Plan") {
            steps {
                dir("Terraform") {
                    sh "terraform plan"
                }
            }
        }

        stage("Terraform Apply") {
            steps {
                dir("Terraform") {
                    sh "terraform apply --auto-approve"
                }
            }
        }

        stage("Deploy to EKS") {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-creds'
                ]]) {

                    sh '''
                    aws eks --region us-east-1 update-kubeconfig --name my-cluster
                    kubectl apply -f k8s/
                    '''
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline finished!"
        }

        success {
            echo "Deployment successful"
            sh "kubectl get pods"
        }

        failure {
            echo "Pipeline failed"
            sh "kubectl get pods || true"
        }
    }
}