pipeline {
    agent any
    environment {
        course = "jenkins"
    }

    // parameters {
    //     string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
    //     text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
    //     booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
    //     choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
    //     password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    // }    
    stages {
        stage ('Read Version') {
          steps {
            script {
              def packageJson = readJSON file: 'package.json'
              def packageVersion = packageJSON.version
              echo "the application version is ${appVersion}"
            }
          }
        }
        stage('Build') {
            steps {
                echo "Build"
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