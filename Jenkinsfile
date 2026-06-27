pipeline{
    agent none
    stages{
        stage('python script'){
            agent{
                docker {image 'python:latest'}
            }
            steps{
                sh'python3 my.py'
            }
        }
        stage('bash script'){
            agent{
                docker {image 'ubuntu:latest'}
            }
            steps{
                sh'bash hostname.sh'
            }
        }
    }
}
