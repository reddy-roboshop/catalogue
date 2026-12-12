pipeline {
    agent any
    environment {
        def appVersion = ""
    }
    stages {
        stage('Read Version') {
            steps {
                script {
                    def packageJSON = readJSON file: 'package.json'
                    appVersion = packageJSON.version
                    echo "The application version is ${appVersion}"
                }
            }
        }
        stage('Build') {
            steps {
                echo "Build ${appVersion}"
            }
        }
        stage('Test') {
            steps {
                echo "Test"
                echo "i am taking course ${course}"
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploy"
            }
        }
    }
    post { 
        always { 
            echo 'I will always say Hello again!'
        }
        success { 
            echo 'I will run when it is success'
        }
        failure { 
            echo 'I will run when its fail'
        }
    }
}