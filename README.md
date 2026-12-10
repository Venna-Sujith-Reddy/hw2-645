# Survey Form: CI/CD with Jenkins, Docker and Kubernetes

Course assignment (SWE 645). A static survey-form web page that is packaged and deployed through an automated pipeline.

![Jenkins](https://img.shields.io/badge/CI-Jenkins-red) ![Docker](https://img.shields.io/badge/Docker-Tomcat%209-blue) ![Kubernetes](https://img.shields.io/badge/Deploy-Kubernetes-326ce5)

## Pipeline (`JenkinsFile`)

1. Check out `main` from GitHub.
2. Read Docker Hub credentials from the Jenkins credential store and generate a build timestamp.
3. Package `src/index.html` into `mywebapp.war`.
4. Build a Docker image (`tomcat:9.0-jdk17`) tagged `survey-app:<timestamp>` and push it to Docker Hub.
5. Patch the image tag and namespace into `kubernetes/deployment.yaml`, then `kubectl apply` the deployment and service.
6. Clean the workspace and remove the local image.

## Files

| Path | Purpose |
|---|---|
| `src/index.html` | the survey form |
| `dockerfile` | Tomcat image that serves the WAR |
| `kubernetes/` | Deployment and Service manifests |
| `JenkinsFile` | declarative pipeline |

Credentials are never stored in the repo; Jenkins injects them at build time.
