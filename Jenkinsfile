pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Install') {
            steps { bat 'python -m pip install -r requirements.txt' }
        }
        stage('Build') {
            steps { bat 'python -m compileall -q .' }
        }
        stage('Test') {
            steps { bat 'python -m pytest -v' }
        }
    }
}