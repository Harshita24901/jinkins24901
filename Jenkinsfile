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
                sh 'terraform init'
            }
        }

        stage('Terraform Validate & Plan') {
            steps {
                sh 'terraform validate'
                sh 'terraform plan -out=tfplan'
            }
        }

        stage('Terraform Apply') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                sh 'terraform apply -auto-approve tfplan'
            }
        }

        stage('Terraform Destroy') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                sh 'terraform destroy -auto-approve'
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
