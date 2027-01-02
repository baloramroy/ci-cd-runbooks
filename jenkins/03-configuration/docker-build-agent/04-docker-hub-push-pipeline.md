# SOP 04: Jenkins Pipeline for Docker Image Build and Push to Docker Hub

## 1. Objective

To configure a Jenkins Pipeline that automatically builds a Docker image and pushes it to Docker Hub.

The Pipeline will use the existing Jenkins Build Agent to:

1. Retrieve application source code from Git.
2. Build a Docker image.
3. Tag the image with the Jenkins build number and `latest`.
4. Authenticate securely with Docker Hub using Jenkins Credentials.
5. Push the Docker image to the Docker Hub repository.
6. Verify the pushed image.

## 2. Scope

This SOP covers:

1. Creating a Docker Hub repository.
2. Generating a Docker Hub access token.
3. Configuring Docker Hub credentials in Jenkins.
4. Updating the Jenkinsfile for image build and push.
5. Configuring the Jenkins Pipeline job.
6. Executing the Pipeline.
7. Verifying the image in Docker Hub.

**Out of Scope:**

- Docker Hub organization and team management.
- Private registry deployment.
- Automated image vulnerability scanning.
- Kubernetes image deployment.
- Argo CD integration.

These activities will be covered separately.

## 3. Infrastructure Details

| Component | Configuration |
|---|---|
| Jenkins Controller | Existing Jenkins Controller |
| Jenkins Build Agent | Existing Docker-enabled Build Agent |
| Agent Label | `linux-build` |
| Source Code Management | Git |
| Container Registry | Docker Hub |
| Pipeline Type | Declarative Pipeline |
| Docker Image | `jenkins-docker-test` |
| Image Tags | Jenkins Build Number and `latest` |
| Jenkins Credential ID | `dockerhub-credentials` |
| Credential Type | Username with password |

**Example Docker Hub image repository:**

```text
<DOCKERHUB_USERNAME>/jenkins-docker-test
```

Replace `<DOCKERHUB_USERNAME>` with your actual Docker Hub username.

## 4. Prerequisites

Before starting, ensure:

- SOP 01 – Docker Build Agent Configuration is completed.
- SOP 02 – Docker Build Agent Verification is completed.
- SOP 03 – Jenkins Pipeline for Docker Image Build is completed.
- Jenkins Build Agent is online and has the `linux-build` label.
- Docker Engine is installed and accessible by `jenkins-agent`.
- Git repository contains the application source code and Jenkinsfile.
- Docker Hub account is available.
- Jenkins has the Credentials functionality available.
- The Jenkins Pipeline can successfully build a Docker image.

## 5. Procedure

### 5.1. Create a Docker Hub Repository

First, create a repository on Docker Hub where Jenkins will push the generated images.

**Step 1: Open Docker Hub**

Navigate to:

```text
https://hub.docker.com/
```

Log in using your Docker Hub account.

**Step 2: Create a Repository**

1. Open the Repositories section.
2. Click **Create Repository**.
3. Enter the following details:

| Field | Value |
|---|---|
| Repository Name | `jenkins-docker-test` |
| Visibility | Private or Public |
| Description | Docker image repository for Jenkins CI/CD testing |

4. Click **Create**.

**Step 3: Verify the Repository**

The repository should be available under your Docker Hub account.

Example:

```text
https://hub.docker.com/r/<DOCKERHUB_USERNAME>/jenkins-docker-test
```

### 5.2. Generate a Docker Hub Access Token

Jenkins should authenticate with Docker Hub using an access token instead of storing your account password.

**Step 1: Open Docker Hub Account Settings**

Navigate to your Docker Hub account settings and open the Personal Access Tokens section.

**Step 2: Generate a New Access Token**

Create a token with the following details:

| Field | Value |
|---|---|
| Token Description | `jenkins-ci-cd` |
| Access Permission | Read & Write |

Use the minimum permission required for the repository operations.

**Step 3: Generate and Copy the Token**

Generate the token and copy it immediately.

Store it securely. Docker Hub may not display the complete token again.

**Important:** Never save the token in the Jenkinsfile, Git repository, shell script, or application source code.

### 5.3. Configure Docker Hub Credentials in Jenkins

Store the Docker Hub username and access token in Jenkins Credentials.

**Step 1: Open Jenkins Credentials**

Navigate to:

```text
Jenkins Dashboard
    → Manage Jenkins
    → Credentials
```

Open the appropriate credential store and domain.

For a credential used by this Pipeline, the Global credentials domain is suitable.

**Step 2: Add Credentials**

Click **Add Credentials**.

Configure the following:

| Field | Value |
|---|---|
| Kind | Username with password |
| Scope | Global |
| Username | Your Docker Hub username |
| Password | Docker Hub access token |
| ID | `dockerhub-credentials` |
| Description | Docker Hub credentials for image push |

**Step 3: Save the Credentials**

Click **Create** or **Save**.

Verify that the credential appears in Jenkins with the ID:

```text
dockerhub-credentials
```

The Pipeline will reference this ID when authenticating with Docker Hub.

### 5.4. Configure the Jenkinsfile

The Jenkinsfile will now perform both Docker image build and push operations.

Open the Git repository containing the application source code.

Update the existing `Jenkinsfile` with the following:

```groovy
pipeline {
    agent {
        label 'linux-build'
    }

    environment {
        IMAGE_NAME = 'jenkins-docker-test'
        DOCKERHUB_REPO = 'your-dockerhub-username/jenkins-docker-test'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout Source') {
            steps {
                echo 'Retrieving application source code from Git...'
                checkout scm
            }
        }

        stage('Verify Source Files') {
            steps {
                sh '''
                    echo "Checking application files..."

                    test -f Dockerfile
                    test -f app.py
                    test -f requirements.txt
                    test -f .dockerignore
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."

                    docker build \
                      -t ${DOCKERHUB_REPO}:${IMAGE_TAG} \
                      -t ${DOCKERHUB_REPO}:latest \
                      .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    echo "Verifying generated images..."

                    docker images ${DOCKERHUB_REPO}
                    docker image inspect ${DOCKERHUB_REPO}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "Logging in to Docker Hub..."

                        echo "$DOCKERHUB_TOKEN" | docker login \
                          --username "$DOCKERHUB_USER" \
                          --password-stdin

                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "Pushing Docker images..."

                        docker push ${DOCKERHUB_REPO}:${IMAGE_TAG}
                        docker push ${DOCKERHUB_REPO}:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image build and push completed successfully.'
        }

        failure {
            echo 'Docker image build or push failed. Check the Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```

**Important:** Replace:

```text
your-dockerhub-username
```

with your actual Docker Hub username before committing the Jenkinsfile.

### 5.5. Understand the Pipeline Changes

| Section | Purpose |
|---|---|
| `DOCKERHUB_REPO` | Defines the Docker Hub repository path. |
| `IMAGE_TAG` | Uses the Jenkins build number as the image tag. |
| `docker build` | Builds the image with Docker Hub-compatible repository tags. |
| `withCredentials` | Makes the stored Jenkins credential available during the required stage. |
| `usernamePassword` | Retrieves the Docker Hub username and access token. |
| `docker login` | Authenticates with Docker Hub using standard input for the token. |
| `docker push` | Uploads the tagged image to Docker Hub. |
| `docker logout` | Logs out after the push operation. |

**Why use `--password-stdin`?**

Passing the access token through standard input avoids placing it directly in the Docker login command-line arguments.

The Pipeline also disables shell command tracing during the credential-handling section to reduce the risk of exposing secrets in logs.

### 5.6. Understand Docker Image Tagging

The Pipeline creates two image tags:

```text
<DOCKERHUB_USERNAME>/jenkins-docker-test:<BUILD_NUMBER>

<DOCKERHUB_USERNAME>/jenkins-docker-test:latest
```

For example, if the Docker Hub username is `exampleuser` and the Jenkins build number is `5`:

```text
exampleuser/jenkins-docker-test:5

exampleuser/jenkins-docker-test:latest
```

The numbered tag identifies a specific Jenkins build.

The `latest` tag is updated to reference the image from the most recent successful build and push.

**Note:** The `latest` tag is a mutable tag. It should not be used as a substitute for a fixed version when deploying production workloads.

### 5.7. Update the Git Repository

After updating the Jenkinsfile, commit and push the changes.

Navigate to the application repository:

```bash
cd /path/to/jenkins-docker-test
```

Check the changes:

```bash
git status
```

Add the updated Jenkinsfile:

```bash
git add Jenkinsfile
```

Commit the changes:

```bash
git commit -m "Add Docker Hub image push stage"
```

Push to the remote repository:

```bash
git push origin main
```

Verify that the updated Jenkinsfile is available in the Git repository.

### 5.8. Configure the Jenkins Pipeline Job

The existing Pipeline job from SOP 03 can be reused.

Open:

```text
Jenkins Dashboard
    → docker-image-build
    → Configure
```

Under the Pipeline section, verify:

| Field | Value |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | Your application Git repository |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

The Jenkins credential used for Git repository checkout is separate from the Docker Hub credential.

Click **Save** if any changes were made.

### 5.9. Execute the Pipeline

Open the Pipeline job:

```text
docker-image-build
```

Click:

```text
Build Now
```

Jenkins will execute the following operations:

1. Allocate the `linux-build` agent.
2. Retrieve application source code from Git.
3. Verify application files.
4. Build the Docker image.
5. Verify the generated image.
6. Retrieve Docker Hub credentials from Jenkins.
7. Authenticate with Docker Hub.
8. Push the numbered image tag.
9. Push the `latest` image tag.
10. Log out from Docker Hub.

### 5.10. Verify Pipeline Execution

Open the latest Jenkins build and select:

```text
Console Output
```

Verify that the following operations completed successfully:

- Git checkout.
- Docker image build.
- Docker image verification.
- Docker Hub authentication.
- Image push.

The Pipeline should finish with:

```text
Finished: SUCCESS
```

If the Pipeline fails during the push stage, review the error message without exposing the Docker Hub access token.

### 5.11. Verify the Image in Docker Hub

Open Docker Hub:

```text
https://hub.docker.com/
```

Navigate to:

```text
Repositories
    → jenkins-docker-test
```

Verify that the following tags are available:

```text
5
latest
```

The actual numbered tag will depend on the Jenkins build number.

Check the repository's tags and confirm that the image upload completed successfully.

### 5.12. Verify Image Pull from Docker Hub

To verify that the image is available remotely, perform a pull test.

On a machine with Docker access, run:

```bash
docker pull <DOCKERHUB_USERNAME>/jenkins-docker-test:5
```

Replace the username and build number with the actual values.

For a private Docker Hub repository, authenticate first using an appropriately authorised Docker Hub account.

Verify the downloaded image:

```bash
docker images <DOCKERHUB_USERNAME>/jenkins-docker-test
```

This confirms that the image is available from Docker Hub and can be retrieved by another Docker host.

## 6. Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Jenkins credential not found | Incorrect credential ID or scope | Verify `dockerhub-credentials` and its visibility to the job |
| Docker Hub authentication failed | Incorrect username or token | Verify the Docker Hub username and access token |
| Access denied during push | Token lacks write permission or account lacks repository access | Check token permissions and repository access |
| Repository does not exist | Incorrect repository name or namespace | Verify the Docker Hub repository path |
| Image tag does not exist | Incorrect image name or build tag | Check the Docker image tags created during the build |
| Docker push failed | Network connectivity or registry issue | Check Docker Hub connectivity and retry |
| Agent unavailable | Build Agent offline or label mismatch | Verify the `linux-build` agent |
| Git checkout failed | Repository URL or Git credentials incorrect | Verify the SCM configuration |

## 7. Security Considerations

1. Never store Docker Hub access tokens directly in Jenkinsfiles.
2. Never commit credentials to Git repositories.
3. Use Jenkins Credentials to manage registry authentication.
4. Use a dedicated Docker Hub access token for Jenkins.
5. Grant only the permissions required for image operations.
6. Avoid printing secrets in Pipeline logs.
7. Restrict access to Jenkins credentials and Pipeline configuration.
8. Remember that Docker group membership grants highly privileged host access.

## 8. Completion Checklist

- [ ] Docker Hub repository created.
- [ ] Docker Hub access token generated.
- [ ] Jenkins credential `dockerhub-credentials` created.
- [ ] Jenkinsfile updated with image build and push stages.
- [ ] Docker Hub repository path configured correctly.
- [ ] Updated Jenkinsfile pushed to Git.
- [ ] Jenkins Pipeline job verified.
- [ ] Docker image built successfully.
- [ ] Docker Hub authentication successful.
- [ ] Numbered image tag pushed successfully.
- [ ] `latest` image tag pushed successfully.
- [ ] Docker Hub repository verified.
- [ ] Image pull test completed successfully.

## 9. Expected Outcome

After completing this SOP, Jenkins will automatically build Docker images from the application source code and push them to Docker Hub.

Each successful Pipeline execution will publish:

- A unique image tag based on the Jenkins build number.
- A `latest` tag pointing to the most recently published image.

**End of SOP 04 – Jenkins Pipeline for Docker Image Build and Push to Docker Hub**