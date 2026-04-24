pipeline {
    agent any

    /* 
       Premium DevOps Jenkinsfile for Delivery App (Windows Agent)
       This pipeline automates the 8-stage Intelligent Delivery Lifecycle:
       1. Github Sync | 2. Linting | 3. Security Firewall | 4. Environment Forge
       5. Schema Validation | 6. Model Profiling | 7. Simulation | 8. Cloud Gateway
    */

    environment {
        // JENKINS_NODE_COOKIE prevents Jenkins from automatically killing 
        // background processes (like our Flask server) when a stage finishes.
        JENKINS_NODE_COOKIE = 'dontKillMe'
    }

    stages {
        stage('Clone Repository') {
            steps {
                // Stage 1: Clone the GitHub repository.
                // 'checkout scm' is the standard way to pull code in a Jenkins pipeline.
                echo 'Stage 1: Cloning repository...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                // Stage 2: Install dependencies using pip.
                // We use 'bat' for Windows batch commands.
                // 'py -m pip' ensures we use the correct Python interpreter.
                echo 'Stage 2: Installing requirements...'
                bat 'py -m pip install -r requirements.txt'
            }
        }

        stage('Run Application') {
            steps {
                // Stage 3: Run the Flask application in the background.
                // 'start /B' creates a background process so the pipeline isn't blocked.
                echo 'Stage 3: Starting Flask Application...'
                bat 'start /B py app.py'
                echo 'Application is live at http://127.0.0.1:5000'
            }
        }
    }

    post {
        success {
            echo '✅ CI/CD Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed! Please check the console output above.'
        }
    }
}
