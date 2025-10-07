pipeline {
  agent any
  stages {
    stage('clone') {
      steps {
        echo 'clone'
      }
    }

    stage('build') {
      steps {
        sh 'ls'
      }
    }

    stage('deploy') {
      parallel {
        stage('deploy') {
          steps {
            echo 'ismail;'
          }
        }

        stage('error') {
          steps {
            echo 'deploye'
          }
        }

      }
    }

  }
  environment {
    NAME = 'shaikh'
  }
}