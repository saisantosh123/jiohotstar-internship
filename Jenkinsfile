pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/saisantosh123/jiohotstar-internship.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                sudo cp target/*.war /opt/tomcat9/webapps/ROOT.war
                sudo /opt/tomcat9/bin/shutdown.sh || true 
                sleep 5
                sudo /opt/tomcat9/bin/startup.sh
                '''
            }
        }
    }
}
