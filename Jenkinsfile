pipeline {
    agent any


    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                bat 'terraform init'
            }
        }

        stage('Terraform Validate & Plan') {
            steps {
                bat 'terraform validate'
                bat 'terraform plan -out=tfplan'
            }
        }

        stage('Terraform Apply') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                bat 'terraform apply -auto-approve tfplan'
            }
        }

        stage('Terraform Destroy') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                bat 'terraform destroy -auto-approve'
            }
        }
    }

    post {
        success {
            script {
                if (params.ACTION == 'apply') {
                    // Saves Harshita.pem to the Jenkins build artifacts so you can download it for RDP
                    archiveArtifacts artifacts: 'Harshita.pem', fingerprint: true
                }
            }
        }
    }
}
