# Welcome to the Jenkins-cicd wiki!


## Features

- Docker build pipeline
- Build logs
- Clone repo and start auto build
- Schedule building
- Push to docker hub

## Jenkins Configurations

1. Jenkins configuration for pipeline using _Jenkinsfile_

```sh
pipeline {
    environment {
        dockerImage = ''
    }
    agent any
        stages {
            stage('Cloning Git') {
                steps {
                    git 'https://github.com/hb0313/Jenkins-cicd.git'
                }
            }
            stage('Building image') {
                steps{
                    withEnv(['PATH+EXTRA=/usr/sbin:/usr/bin:/sbin:/bin']) {
                        sh("sh run.sh")
                    }
                }
            }
            stage('Cleaning pipeline') {
                steps{
                    withEnv(['PATH+EXTRA=/usr/sbin:/usr/bin:/sbin:/bin'])
                        sh("docker rmi git/appbuild")
                }
            }
        }
}
```


2. Jenkins freestyle build using shell executable


```sh
#!/bin/bash

# Docker hub login
docker login --username=hb0313 --password=$DOCKER_SECRET

exec > log.txt 2>&1

echo "Starting build..."
(
    # Building image and pushing to docker hub
    docker build -t alpha-app .
    docker image tag alpha-app hb0313/alpha-app:latest
    docker image push hb0313/alpha-app:latest
) ||:
(
        # if build fails
	echo "Check logs"
)

cat log.txt


# commiting to Git
echo "Creating branch..."
git push origin --delete jenkins-build/logs
git checkout -b jenkins-build/logs

echo "Adding logs"
git add log.txt

echo "Committing logs"
git commit -m "logs added"

echo "Pushing logs"
git push -u origin jenkins-build/logs
git checkout master

#Post build cleaning workspace
echo "Cleaning build cache..."
rm -f log.txt
docker rmi alpha-app
```