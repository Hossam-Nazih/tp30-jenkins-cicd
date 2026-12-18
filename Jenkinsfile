pipeline {
    agent any
    tools {
        maven 'maven'
    }

    stages {
        stage('Git Clone') {
            steps {
                script {
                    checkout([$class: 'GitSCM',
                        branches: [[name: 'main']],
                        userRemoteConfigs: [[url: 'https://github.com/Hossam-Nazih/tp30-jenkins-cicd.git']]
                    ])
                }
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Create Docker Image') {
            steps {
                sh 'docker build -t hossam/pos .'
            }
        }

        stage('Run') {
            steps {
                script {
                    sh 'docker rm -f test-pos || true'
                    sh 'docker run --name test-pos -d -p 8585:8282 hossam/pos'
                }
            }
        }
    }
}
