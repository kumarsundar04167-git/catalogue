@Library('jenkins-shared-library') _ 

def configmap = [
    project = "roboshop",
    component = "catalogue"
]
if (env.BRANCH_NAME.equalsIgnorCase('main')){
    echo "we will deal later"
}
else{
    nodejsEKSPipeline(configmap)
}