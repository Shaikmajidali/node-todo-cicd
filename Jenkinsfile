@Library('Shared') _

pipeline {
    agent {
        label 'agent-ali'
    }

    stages {
        stage('Hello') {
            steps {
                hello()
            }
        }

        stage('Code') {
    steps {
        gitClone('https://github.com/Shaikmajidali/node-todo-cicd.git', 'master')
    }
}

        stage('Build') {
            steps {
                dockerBuild('todo-list')
            }
        }

        stage('Deploy') {
            steps {
                dockerDeploy('todo-app', 'todo-list:latest')
            }
        }
    }
}
