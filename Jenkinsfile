pipeline {
 agent any

 stages {

  stage('Clone Code') {
   steps {
    git branch: 'main',
    url: 'https://github.com/sangramkadam0055/SANGRAM-KADAM-SK.git'
   }
  }

  stage('Build') {
   steps {
    echo "Build चालू आहे..."
   }
  }

  stage('Test') {
   steps {
    echo "Testing चालू आहे..."
   }
  }
 }
}
