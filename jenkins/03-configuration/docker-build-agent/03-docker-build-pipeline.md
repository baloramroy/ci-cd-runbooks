# SOP 03: Jenkins Pipeline for Docker Image Build

## 1. Objective

To configure a Jenkins Pipeline that automatically builds a Docker image from application source code stored in a Git repository.

The Pipeline will use the existing Jenkins Build Agent to:

1. Retrieve application source code from Git.
2. Execute the Docker build process.
3. Tag the generated Docker image.
4. Verify that the image has been created successfully.

## 2. Scope

This SOP covers:

1. Preparing the application Git repository.
2. Configuring a Jenkins Pipeline job.
3. Configuring Pipeline execution on the Docker Build Agent.
4. Retrieving source code from Git.
5. Creating a Jenkinsfile.
6. Building a Docker image through Jenkins.
7. Verifying the build result.

**Out of Scope:**

- Docker Hub authentication.
- Pushing images to Docker Hub or private registries.
- SonarQube code analysis.
- Trivy vulnerability scanning.
- Kubernetes deployment.

These activities will be covered in separate SOPs.

## 3. Infrastructure Details

| Component | Configuration |
|---|---|
| Jenkins Controller | Existing Jenkins Controller |
| Jenkins Build Agent | Existing Docker-enabled Build Agent |
| Agent Label | `linux-build` |
| Agent User | `jenkins-agent` |
| Operating System | RHEL 9 / CentOS Stream 9 |
| Source Code Management | Git |
| Pipeline Type | Declarative Pipeline |
| Build Tool | Docker Engine |
| Docker Image | `jenkins-docker-test` |
| Image Tag | Jenkins Build Number |

## 4. Prerequisites

Before starting, ensure:

- Jenkins Controller is running.
- Jenkins Build Agent is connected and online.
- The Build Agent has the `linux-build` label.
- Docker Engine is installed on the Build Agent.
- The `jenkins-agent` user can execute Docker commands.
- Git is installed on the Build Agent.
- A Git repository is available containing the application source code.
- Jenkins has the required Git functionality available through its installed plugins.

## 5. Procedure

### 5.1. Prepare the Application Git Repository

The application source code must be stored in a Git repository so Jenkins can retrieve it during Pipeline execution.

The repository should contain the following files:

```text
jenkins-docker-test/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── Jenkinsfile
```

The application files should be the same files created and tested in SOP 02.

**Important:** The `Jenkinsfile` will be created in this SOP.

### 5.2. Upload Application Source Code to Git

If the application is not already stored in Git, initialize a repository from the application directory.

Navigate to the application directory:

```bash
cd /path/to/jenkins-docker-test
```

Initialize Git:

```bash
git init
```

Configure the default branch:

```bash
git branch -M main
```

Add the application files:

```bash
git add .
```

Commit the files:

```bash
git commit -m "Initial Docker test application"
```

Add the remote repository:

```bash
git remote add origin <GIT_REPOSITORY_URL>
```

Push the application source code:

```bash
git push -u origin main
```

Replace `<GIT_REPOSITORY_URL>` with your actual repository URL.

Verify that the application files are available in the remote Git repository.

### 5.3. Create the Jenkinsfile

The Jenkinsfile defines the Pipeline stages and the commands Jenkins must execute.

Create a file named:

```text
Jenkinsfile
```

Place it in the root directory of the Git repository.

Add the following Declarative Pipeline:

```groovy
pipeline {
    agent {
        label 'linux-build'
    }

    environment {
        IMAGE_NAME = 'jenkins-docker-test'
        IMAGE_TAG  = "${BUILD_NUMBER}"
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
                    ls -la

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
                      -t ${IMAGE_NAME}:${IMAGE_TAG} \
                      -t ${IMAGE_NAME}:latest \
                      .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    echo "Verifying generated Docker images..."

                    docker images ${IMAGE_NAME}
                    docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'Docker image build completed successfully.'
        }

        failure {
            echo 'Docker image build failed. Check the Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```

### 5.4. Understand the Jenkinsfile

| Section | Purpose |
|---|---|
| `pipeline` | Defines a Declarative Pipeline. |
| `agent` | Specifies where the Pipeline will execute. |
| `label 'linux-build'` | Selects the Docker-enabled Build Agent. |
| `environment` | Defines environment variables for the Pipeline. |
| `stages` | Contains the individual Pipeline stages. |
| `checkout scm` | Retrieves source code from the configured SCM repository. |
| `sh` | Executes Linux shell commands on the Build Agent. |
| `docker build` | Builds and tags the Docker image. |
| `docker image inspect` | Verifies the generated image. |
| `post` | Defines actions after Pipeline execution. |

**Image tagging:**

The Pipeline generates two tags:

- `jenkins-docker-test:<BUILD_NUMBER>` – identifies the specific Jenkins build.
- `jenkins-docker-test:latest` – points to the most recently built image using this tag.

For example, if the Jenkins build number is `5`, the generated tags will be:

```text
jenkins-docker-test:5
jenkins-docker-test:latest
```

### 5.5. Create a Jenkins Pipeline Job

Log in to the Jenkins Controller.

**Step 1: Open Jenkins Dashboard**

Navigate to:

```text
Jenkins Dashboard
```

**Step 2: Create a New Item**

1. Click **New Item**.
2. Enter the job name:

```text
docker-image-build
```

3. Select **Pipeline**.
4. Click **OK**.

**Step 3: Configure the Pipeline**

Under the Pipeline section, select:

```text
Definition: Pipeline script from SCM
```

Configure the following:

| Field | Value |
|---|---|
| SCM | Git |
| Repository URL | Your Git repository URL |
| Credentials | Select repository credentials if required |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

**Step 4: Configure Git Credentials**

For a private Git repository:

1. Navigate to Jenkins Credentials.
2. Add the required Git credentials.
3. Select the credentials in the Pipeline SCM configuration.

For a public repository, credentials may not be required.

**Step 5: Save the Job**

Click **Save** to complete the Pipeline job configuration.

### 5.6. Execute the Pipeline

Open the newly created Pipeline job:

```text
docker-image-build
```

Click:

```text
Build Now
```

Jenkins will:

1. Schedule the job on an available agent with the `linux-build` label.
2. Retrieve the application source code.
3. Verify the required application files.
4. Build the Docker image.
5. Verify the generated image.

### 5.7. Verify Pipeline Execution

Open the latest build and select:

```text
Console Output
```

Review the output for the following operations:

- Agent allocation.
- Git checkout.
- Application file verification.
- Docker image build.
- Docker image inspection.

The Pipeline should finish with:

```text
Finished: SUCCESS
```

### 5.8. Verify the Image on the Build Agent

Log in to the Jenkins Build Agent and check the generated image.

```bash
sudo -u jenkins-agent docker images jenkins-docker-test
```

Example output:

```text
REPOSITORY           TAG       IMAGE ID       CREATED          SIZE
jenkins-docker-test  5         abc123def456   1 minute ago     180MB
jenkins-docker-test  latest    abc123def456   1 minute ago     180MB
```

The actual image ID, size, and build tag will depend on your execution.

Verify the image details:

```bash
sudo -u jenkins-agent docker image inspect jenkins-docker-test:5
```

Replace `5` with the actual Jenkins build number.

**Note:** The image is created on the Docker Build Agent. It is not automatically available on the Jenkins Controller or other servers.

### 5.9. Execute Another Build

Make a small change to the application source code.

Commit and push the change to the Git repository:

```bash
git add .
git commit -m "Update test application"
git push origin main
```

Run the Jenkins Pipeline again.

Verify that:

- Jenkins retrieves the latest source code.
- A new Docker image is built.
- The new build number is used as the image tag.
- The `latest` tag is updated.

For example:

```text
jenkins-docker-test:5
jenkins-docker-test:6
jenkins-docker-test:latest
```

The previous numbered image tag remains available unless it is removed separately.

## 6. Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| No agent available | Build Agent is offline or label is incorrect | Verify agent connection and `linux-build` label |
| Git checkout failed | Incorrect repository URL or credentials | Verify SCM configuration and credentials |
| Jenkinsfile not found | Incorrect Script Path or file location | Confirm that `Jenkinsfile` is in the repository root |
| Docker permission denied | Agent process does not have Docker group access | Verify group membership and reconnect the agent |
| Docker build failed | Dockerfile or dependency issue | Review the Docker build output |
| Image not found | Build stage failed or used a different image tag | Check the build stage and image name |
| Port or application issue | Not relevant to the image build itself | Perform runtime testing separately using SOP 02 procedures |

## 7. Completion Checklist

- [ ] Application source code uploaded to Git.
- [ ] Jenkinsfile created in the repository root.
- [ ] Jenkins Pipeline job created.
- [ ] Git repository configured in Jenkins.
- [ ] Git credentials configured if required.
- [ ] Pipeline configured to use `linux-build`.
- [ ] Source code checkout completed successfully.
- [ ] Application files verified.
- [ ] Docker image built successfully.
- [ ] Docker image tagged with Jenkins build number.
- [ ] `latest` tag created.
- [ ] Docker image verified on the Build Agent.
- [ ] A second build tested successfully.

## 8. Expected Outcome

After completing this SOP, Jenkins should be able to automatically retrieve application source code from Git and build Docker images on the configured Build Agent.

The image will be available locally on the Build Agent with a Jenkins build number tag and a `latest` tag.

**End of SOP 03 – Jenkins Pipeline for Docker Image Build**