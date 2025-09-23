pipeline {
    agent any
    stages {
        stage('Checkout SCM') {
            steps {
                checkout([$class: 'GitSCM', 
                          branches: [[name: '*/main']], 
                          userRemoteConfigs: [[url: 'https://github.com/RivetingRob/SIT223_Task_8.1C-.git']]])
            }
        }
        stage('Example') {
            steps {
                echo 'Hello Jenkins!'
            }
        }
    }
}
