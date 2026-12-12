pipeline {
    agent any
    environment {
        def appVersion = ""
        acc_id = "190771706554"
        project = "roboshop"
        component = "catalogue"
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
        stage('Install Dependies') {
            steps {
                script {
                    sh """
                        npm install 
                    """

                }
            }
        }
        stage('Docker Build') {
            steps {
                script {
                    withAWS(region: 'us-east-1', credentials: 'aws-cred') {
                        sh """
                            aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${acc_id}.dkr.ecr.us-east-1.amazonaws.com
                            docker build -t ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} .
                            docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion}
                        """
                    }
                }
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