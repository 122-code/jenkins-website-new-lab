pipeline {
    agent any

    stages {

        // ✅ CI START
        stage('Checkout Code') {
            steps {
                echo "Pulling code from GitHub..."
                checkout scm
            }
        }

        stage('Validate Files') {
            steps {
                echo "Validating website files..."
                bat 'dir'
            }
        }
        // ✅ CI END

        // 🚀 CD START
        stage('Deploy Website') {
            steps {
                echo "Deploying website..."

                bat '''
                if not exist C:\\deploy mkdir C:\\deploy
                xcopy /E /I /Y %WORKSPACE%\\* C:\\deploy\\
                '''
            }
        }

        stage('Run Website') {
            steps {
                echo "Opening website in browser..."
                bat 'start C:\\deploy\\index.html'
            }
        }
        // 🚀 CD END
    }

    post {
        success {
            echo "✅ Website deployed successfully"
        }
        failure {
            echo "❌ Deployment failed"
        }
    }
}