pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/jaybecca/devops-project-2.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t devops-project-2 .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop project2-web || true
                docker rm project2-web || true

                docker run -d \
                  --name project2-web \
                  -p 8083:80 \
                  devops-project-2
                '''
            }
        }
    }
}
