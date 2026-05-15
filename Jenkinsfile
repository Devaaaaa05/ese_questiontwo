pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    stages {

        stage('Clone') {
            steps {
                echo 'Cloning GitHub repository'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Build React App') {
            steps {
                bat 'npm run build'
            }
        }

        stage('Deploy to Local Server') {
            steps {

                bat '''
                mkdir C:\\webapp
                xcopy build C:\\webapp /E /H /C /I /Y
                '''
            }
        }

    }
}
