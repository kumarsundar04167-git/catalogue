// pre build section
pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        def appVersion = ""
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    
   

    //  build section
    stages {
        stage ('read version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    appVersion = packageJson.version
                    echo "the application version is : ${appVersion}"
                }
            }
        }
        stage('install dependencies') {
            steps {
                script{
                    sh """
                        npm install
                      
                    """
                }
            }
        }
        stage ('Docker build'){
            steps{
                script{
                    sh """
                       docker build -t catalogue:${appVersion} .
                    """
                }
            }
        }
        stage('Test') {
            steps {
                script{
                    sh """
                      echo "Running tests"
                      
                    """
                }
            }
        }
        stage('Deploy') {
             when {
                // Evaluates the boolean parameter directly
                expression { "${params.DEPLOY}" == "true" }
            }
            /* input {
                message "Should we continue?"
                ok "Yes, we should."
                submitter "alice,bob"
                parameters {
                    string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
                } */

            steps {
                script{
                    sh """
                      echo "Deploying application"
                      
                    """
                }
            }
        }

    }
    // post build section, here configuration of slack or email takes place
    post {
        always {
            echo "Pipeline execution completed"
        }
        success {
            echo "Pipeline execution success"
        }
        failure {
            echo "Pipeline execution  failed"
        }
    }
}
   
