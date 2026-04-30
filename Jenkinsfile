pipeline {
    agent any

    environment {
        SONAR_TOKEN = credentials('SONAR_TOKEN')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Kane2710/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Program Files\\nodejs\\node.exe" -v'
                bat '"C:\\Program Files\\nodejs\\npm.cmd" -v'
                bat '"C:\\Program Files\\nodejs\\npm.cmd" install'
            }
        }

        stage('Run Tests') {
            steps {
                bat '"C:\\Program Files\\nodejs\\npm.cmd" test || exit /b 0'
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat '"C:\\Program Files\\nodejs\\npm.cmd" run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                bat '"C:\\Program Files\\nodejs\\npm.cmd" audit || exit /b 0'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                bat '''
                if not exist sonar-scanner (
                    powershell -NoProfile -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri 'https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.0.1.6346-windows-x64.zip' -OutFile 'sonar-scanner.zip'"
                    powershell -NoProfile -ExecutionPolicy Bypass -Command "Expand-Archive -Path 'sonar-scanner.zip' -DestinationPath '.' -Force"
                    ren sonar-scanner-8.0.1.6346-windows-x64 sonar-scanner
                )

                sonar-scanner\\bin\\sonar-scanner.bat -Dsonar.token=%SONAR_TOKEN%
                '''
            }
        }
    }

    post {
        always {
            echo 'DevSecOps pipeline completed. Check Jenkins console output and SonarCloud dashboard for analysis results.'
        }
    }
}