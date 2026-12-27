// pre build section
pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        def appVersion = ""
        acc_id = "058713399304"
        project = "roboshop"
        component = "catalogue"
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

        stage('unit tests') {
            steps {
                script{
                    sh """
                        npm install
                      
                    """
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                // Must match the name configured in Manage Jenkins > System
                withSonarQubeEnv('Sonar-Server') {
                    sh '''
                        ${tool 'sonar-8'}/bin/sonar-scanner 
                        
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    // Pauses pipeline until SonarQube webhook responds; aborts if status != OK
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        stage ('Docker build'){
            steps{
                script{
                    withAWS(credentials: 'aws-creds', region: 'us-east-1') {
                        sh """
                        
                        aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${acc_id}.dkr.ecr.us-east-1.amazonaws.com

                        docker build -t ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} .

                        docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} 
                        """
                       
                    }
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
   
