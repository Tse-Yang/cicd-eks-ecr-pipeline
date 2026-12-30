#!/usr/bin/env groovy

@Library('maven-shared-lib')_

pipeline {
    agent any
    tools {
        maven 'maven-3.9'
    }

    stages {
        stage("test") {
            steps {
                script{
                    test()

                }
            }
        }
        stage("build jar") {
            steps {
                script{
                    buildJar()
                }
            }
        }
        stage("build and push image") {
            steps {
                script{
                    echo "build and push image"  
                }
            }
        }
        stage("deploy") {
            steps {
                script{
                   echo 'deploying the application'  
                }
            }
        }
    }
}