def commit_id
pipeline {
    agent any

    environment {
        // Jenkins itself runs on Java 21; the build tools use Java 17.
        JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
        IMAGE = 'seiif/position-simulator'
    }

    stages {
        stage('Preparation') {
            steps {
                checkout scm
                sh "git rev-parse --short HEAD > .git/commit-id"
                script {
                    commit_id = readFile('.git/commit-id').trim()
                }
            }
        }
        stage('Build') {
            steps {
                echo 'Building....'
                sh 'mvn -B clean install'
                echo 'build complete'
            }
        }
        stage('Code Quality') {
            steps {
                // 'code-quality' is the SonarQube server name configured in
                // Manage Jenkins > System. It injects the URL and the token.
                withSonarQubeEnv('code-quality') {
                    sh 'mvn -B sonar:sonar'
                }
            }
        }
        stage('Image Build') {
            steps {
                echo 'Building docker image....'
                sh "docker build -t ${IMAGE}:${commit_id} ."
                echo 'Pushing docker image to Docker Hub....'
                sh "docker push ${IMAGE}:${commit_id}"
                echo 'push complete'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to Kubernetes'
                sh "sed -i -r 's|richardchesterwood/k8s-fleetman-position-simulator:release2|${IMAGE}:${commit_id}|' workloads.yaml"
                sh "kubectl apply -f workloads.yaml"
                sh "kubectl rollout status deployment/position-simulator --timeout=300s"
                sh 'kubectl get pods'
                echo 'deployment complete'
            }
        }
    }
}
