In this lab, a Jenkins pipeline is configured to build and push a Docker image using a 
Jenkinsfile stored in a subfolder within the devopscourse GitHub repository. A new pipeline 
job is created, selecting “Pipeline script from SCM” and specifying the Git repository URL, 
branch (main), and the correct script path (pushdockerimage/Jenkinsfile). After saving, the 
job is triggered to build the Docker image and push it to the container registry, showcasing 
Jenkins' integration with Docker and Git for automated CI/CD workflows. 
