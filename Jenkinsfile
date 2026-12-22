pipeline {
    agent any

    parameters {
        choice(name: 'ACTION', choices: ['apply', 'destroy', 'plan'], description: 'Terraform action to run')
        string(name: 'TARGET', defaultValue: 'dev', description: 'Environment value')
        choice(name: 'LEVEL', choices: ['quick', 'full'], description: 'How much to run')
        booleanParam(name: 'Fail_on_purpose', defaultValue: false, description: 'Fail the build')
    }

    environment {
        APP_NAME = 'sre-lab'
        greetings = "building ${env.JOB_NAME}"
        AWS_DEFAULT_REGION = 'us-east-2'
        AWS_ACCESS_KEY_ID = credentials('harshita12')
        AWS_SECRET_ACCESS_KEY = credentials('harshita123')
    }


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
                sh 'terraform destroy -auto-approve tfplan'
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
