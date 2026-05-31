pipeline {
  agent any

  environment {
    IMAGE_NAME = "new-devops"
    IMAGE_TAG = "1.3"
    CONTAINER_NAME = "new-devops-jenkins"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
      }
    }

    stage('Test Image') {
      steps {
        sh 'docker run --rm $IMAGE_NAME:$IMAGE_TAG nginx -t'
      }
    }

    stage('Deploy Container') {
      steps {
        sh '''
          docker rm -f $CONTAINER_NAME || true
          docker run -d --name $CONTAINER_NAME -p 8082:80 $IMAGE_NAME:$IMAGE_TAG
        '''
      }
    }
  }
}
