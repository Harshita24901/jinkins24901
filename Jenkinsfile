pipeline {
    agent any



    // environment {

    //     AWS_DEFAULT_REGION = 'us-east-2'
    //     AWS_ACCESS_KEY_ID = credentials('harshita12')
    //     AWS_SECRET_ACCESS_KEY = credentials('harshita123')
    // }


    stages {
        // stage('Checkout') {
        //     steps {
        //         checkout scm
        //     }
        // }

        // stage('Terraform Init') {
        //     steps {
        //         sh 'terraform init'
        //     }
        // }

        // stage('Terraform Validate & Plan') {
        //     steps {
        //         sh 'terraform validate'
        //         sh 'terraform plan'
        //     }
        // }

        // stage('Terraform Apply') {
        //     steps {
        //         sh 'terraform apply -auto-approve'
        //     }
        // }

        // stage('Terraform Destroy') {
        //     steps {
        //         sh 'terraform destroy -auto-approve'
        //     }
        // }

        stage('docker'){
            steps{
                sh '''
                docker build -t harshita.1.0 .
                kind load docker-image harshita.1.0 --name class
                kubectl run harshita-pod harshita.1.0 .
                '''
            }
        }
    }

}
