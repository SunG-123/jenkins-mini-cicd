pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/SunG-123/jenkins-mini-cicd.git'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    echo "Running basic validation..."
                    test -f index.html
                    echo "HTML file exists!"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    scp -o StrictHostKeyChecking=no index.html ec2-user@172.31.39.158:/var/www/html/index.html
                '''
            }
        }
    }
}
