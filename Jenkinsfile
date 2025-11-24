pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-repo-url.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'        // or pip install, maven, gradle, etc.
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'      // or your build command
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'           // run tests
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'     // replace with deploy commands
            }
        }
    }
}

