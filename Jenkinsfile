pipeline {

    agent any 

    tools {
        nodejs "node22"
    }

    environment {
        PATH = "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
        MAX_RETRIES = "3"
        DELAY_RETRIES = "30"
        DOCKER_REGISTRY = "docdon0007"
        SERVICES = "user,ride,captain,gateway"
    }

    options {
        timestamps()
        timeout(time: 1, unit: "HOURS")
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: "SKIPS_TEST", defaultValue: true, description: "skip test stage")
        booleanParam(name: "SKIPS_BUILD", defaultValue: true, description: "skip build stage")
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
                    def max_retries = env.MAX_RETRIES.toInteger()
                    def delay = env.DELAY_RETRIES.toInteger()
                    def services = env.SERVICES.split(',')
                    def parallelSteps = [:]

                    for (service in services) {
                        parallelSteps[service] = {
                            dir(service) {
                                retryWithDelay({
                                    sh "npm install"
                                }, max_retries, delay)
                            }
                        }
                    }
                    parallel parallelSteps
                }
            }
        }

        stage("Build Services") {
            when {
                expression { params.SKIPS_BUILD == false }
            }
            steps {
                script {
                    def max_retries = env.MAX_RETRIES.toInteger()
                    def delay = env.DELAY_RETRIES.toInteger()
                    def services = env.SERVICES.split(',')
                    def parallelSteps = [:]

                    for (service in services) {
                        parallelSteps[service] = {
                            dir(service) {
                                retryWithDelay({
                                    sh "npm run build"
                                }, max_retries, delay)
                            }
                        }
                    }
                    parallel parallelSteps
                }
            }
        }

        stage("Run Tests") {
            when {
                expression { params.SKIPS_TEST == false }
            }
            steps {
                script {
                    def max_retries = env.MAX_RETRIES.toInteger()
                    def delay = env.DELAY_RETRIES.toInteger()
                    def services = env.SERVICES.split(',')
                    def parallelSteps = [:]

                    for (service in services) {
                        parallelSteps[service] = {
                            dir(service) {
                                retryWithDelay({
                                    sh "npm test"
                                }, max_retries, delay)
                            }
                        }
                    }
                    parallel parallelSteps
                }
            }
        }

        stage("Create Artifact") {
            steps {
                script {
                    def max_retries = env.MAX_RETRIES.toInteger()
                    def delay = env.DELAY_RETRIES.toInteger()
                    def services = env.SERVICES.split(',')
                    def parallelSteps = [:]

                    for (service in services) {
                        parallelSteps[service] = {
                            dir(service) {
                                retryWithDelay({
                                    sh "zip -r ${service}.zip ."
                                }, max_retries, delay)
                            }
                        }
                    }
                    parallel parallelSteps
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
                    def max_retries = env.MAX_RETRIES.toInteger()
                    def delay = env.DELAY_RETRIES.toInteger()
                    def services = env.SERVICES.split(',')
                    def parallelSteps = [:]

                    for (service in services) {
                        parallelSteps[service] = {
                            dir(service) {
                                retryWithDelay({
                                    sh "docker build -t ${DOCKER_REGISTRY}/${service}:${env.BUILD_NUMBER} ."
                                }, max_retries, delay)
                            }
                        }
                    }
                    parallel parallelSteps
                }
            }
        }

        stage("Push to ECR") {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-creds',
                    accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                    secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                ]]) {

                    script {
                        def services = env.SERVICES.split(',')
                        def parallelSteps = [:]

                        def region = "us-east-1"
                        def accountId = "YOUR_AWS_ACCOUNT_ID"

                        sh """
                        aws ecr get-login-password --region ${region} | docker login --username AWS --password-stdin ${accountId}.dkr.ecr.${region}.amazonaws.com
                        """

                        for (service in services) {
                            parallelSteps[service] = {
                                sh """
                                docker tag ${DOCKER_REGISTRY}/${service}:${env.BUILD_NUMBER} ${accountId}.dkr.ecr.${region}.amazonaws.com/${service}:${env.BUILD_NUMBER}
                                docker push ${accountId}.dkr.ecr.${region}.amazonaws.com/${service}:${env.BUILD_NUMBER}
                                """
                            }
                        }
                        parallel parallelSteps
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
                    script {
                        def max_retries = env.MAX_RETRIES.toInteger()
                        def delay = env.DELAY_RETRIES.toInteger()
                        def services = env.SERVICES.split(',')
                        try{
                        retryWithDelay({
                            sh '''
                            aws eks --region us-east-1 update-kubeconfig --name my-cluster
                            kubectl apply -f k8s/
                            '''
                        }, max_retries, delay)
                        for (service in services){
                            sh "kubectl rollout status deployment/${service}"
                        }
                        }catch(Exception e){
                          echo "Deployment failed starting rollback..."
                          for(service in services){
                            sh "kubectl rollout undo deployment/${service}"
                          }
                          error("Rollback executed due to failed")
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline finished!"
        }

        success {
            sendSlackMessage("SUCCESS")
        }

        failure {
        sendSlackMessage("FAILED")
        }
        unstable{
            sendSlackMessage("UNSTABLE")
        }
    }
}


def retryWithDelay(closure body, int maxRetries, int delay) {
    for (int attempt = 1; attempt <= maxRetries; attempt++) {
        try {
            body()
            return
        } catch (Exception e) {

            echo "Attempt ${attempt}/${maxRetries} failed"

            if (attempt == maxRetries) {
                error("Failed after ${maxRetries} attempts")
            }

            echo "Waiting for ${delay} seconds before retry..."
            sleep(time: delay, unit: "SECONDS")
        }
    }
}


def sendSlackMessage(String status){
    color ="#36a64f" 
    if (status == "FAILED"){
        color =  
    }else if(status == "UNSTABLE"){
        color = 
    }

    slackSend(
        channel: "#devops",
        color: color ,
        message: """ 
        *${status}*: Job ${env.JOB_NAME} #${env.BUILD_NUMBER}
        URL: ${env.BUILD_URL}
        """
    )   
}