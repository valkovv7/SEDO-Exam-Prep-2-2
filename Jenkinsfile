pipeline {
    agent {
        docker {
            image 'mcr.microsoft.com/dotnet/sdk:6.0'
            args '-u root'
        }
    }

    stages {

        stage('Checkout the repository') {
            steps {
                checkout scm
            }
        }

        stage('Restore dependencies') {
            steps {
                sh 'dotnet restore'
            }
        }

        stage('Build the app') {
            steps {
                sh 'dotnet build --no-restore'
            }
        }

        stage('Test the app') {
            steps {
                sh 'dotnet test --no-build --verbosity normal'
            }
        }
    }
}
