#!/usr/bin.env groovy

pipeline {   
    agent any
    tools {
        maven 'maven-3.9'
    }
    stages {
        stage("increment version") {
            steps {
                script {
                    echo 'incrementing app version...'
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                }
            }
        }    
        stage("build app") {
            steps {
                script {
                    echo "Building the application..."
                    sh 'mvn clean package'

                }
            }
        }
        stage("build image") {
            steps {
                script {
                    echo "Building the image..."
                    sh "docker build -t tseyan/my-jm-app:${IMAGE_NAME} ."
                    withCredentials([usernamePassword(
                        credentialsId: "docker-hub-repo",
                        usernameVariable: 'USER',
                        passwordVariable: 'PASS'
                    )]) {
                        sh 'echo $PASS| docker login -u $USER --password-stdin'
                        sh "docker push tseyan/my-jm-app:${IMAGE_NAME}"
                    }
                }
            }
        }

        stage("deploy") {
            steps {
                script {
                    echo "Deploy the application..."

                }
            }
        }
        stage("commit version update") {
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: "jenkins2026",
                        usernameVariable: "USER",
                        passwordVariable: "PASS"
                    )]) {
                        sh 'git remote set-url origin "https://$USER:$PASS@gitlab.com/Tseyang/cicd-eks-ecr-pipeline.git"'
                        sh 'git add .'
                        sh 'git commit -m "ci:version bump"'
                        sh 'git push origin HEAD:jenkins-jobs'
                    }
                }
            }
        }               
    }
} 
