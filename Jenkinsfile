pipeline{
	agent any
	stages{
		stage("Fetch Code"){
			steps{
			   git branch:'main',url:"https://github.com/Firstname-lastname1054/assignment5.git"
			}	
		}
	
       
                stage("Build Image"){
                        steps{
			   sh 'docker build -t firstnamelastname4435/app-5:${BUILD_NUMBER} .'
                        }
                }
        

        
                stage("Docker login"){
                        steps{
			script {
				withCredentials([usernamePassword(credentialsId: 'docker_4435', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
				sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin "
				}
				} 
                        }
                }
        

        
                stage("Push Image to Docker"){
                        steps{
				sh 'docker push firstnamelastname4435/app-5:${BUILD_NUMBER}'
                        }
                }
        
        
                stage("Update Image"){
                        steps{
                                sh 'kubectl set image deployment app1 app-5=firstnamelastname4435/app-5:${BUILD_NUMBER}'
                        }
                }
        }
}
