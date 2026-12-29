pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Install') {
            steps { bat '"C:\\Program Files\\Python313\\python.exe" -m pip install -r requirements.txt' }
        }
        stage('Build') {
            steps { bat '"C:\\Program Files\\Python313\\python.exe" -m compileall -q .' }
        }
        stage('Test') {
            steps { bat '"C:\\Program Files\\Python313\\python.exe" -m pytest -v' }
        }
    }
}