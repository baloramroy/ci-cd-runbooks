# **SOP: Configure Jenkins Build Agent for Docker Image Build**

This SOP will extend your existing **Jenkins Build Agent Setup and Configuration**. We will keep your current Jenkins Controller, SSH connection, agent user, and node configuration unchanged.

Your objective is to make the existing Linux Build Agent capable of:

1. Checking out application source code from Git.
2. Building Docker images using a Dockerfile.
3. Tagging Docker images.
4. Testing the generated images.
5. Pushing images to Docker Hub or a private container registry.
6. Preparing images for deployment through your CI/CD pipeline.

---

## **1. Target Architecture**

```mermaid
flowchart TB
    subgraph JC["Jenkins Controller"]
        JC_DESC["Pipeline Management<br/>Scheduling · Credentials"]
    end

    subgraph BA["Jenkins Build Agent — RHEL 9 / CentOS Stream 9"]
        GIT["Git<br/>Source checkout"]
        DE["Docker Engine<br/>Image building"]
        DCLI["Docker CLI<br/>Build and test"]
        IS["Image Storage<br/>Local image repository"]
    end

    subgraph CR["Container Registry"]
        CR_DESC["Docker Hub / Harbor / AWS ECR"]
    end

    JC -->|"SSH · TCP 22"| BA
    GIT --> DE
    DE --> DCLI
    DCLI --> IS
    IS -->|"Push image"| CR

    classDef controller fill:#e8f0fe,stroke:#4285f4,stroke-width:2px
    classDef agent fill:#e6f4ea,stroke:#34a853,stroke-width:2px
    classDef registry fill:#fce8e6,stroke:#ea4335,stroke-width:2px

    class JC,JC_DESC controller
    class BA,GIT,DE,DCLI,IS agent
    class CR,CR_DESC registry
```

**Execution model:** Jenkins Controller schedules the pipeline, while Docker image building and testing happen on the Build Agent.

---

## **2. Prerequisites**

Your existing agent setup already covers the Jenkins SSH connection and Java runtime. The following additional requirements are needed.

| Component          | Requirement                                 |
| ------------------ | ------------------------------------------- |
| OS                 | RHEL 9 / CentOS Stream 9                    |
| Jenkins agent user | `jenkins-agent`                             |
| Java               | Existing supported Java installation        |
| Docker Engine      | Required                                    |
| Docker CLI         | Required                                    |
| Git                | Required for source checkout                |
| Network            | Container registry access                   |
| Storage            | Sufficient space for images and build cache |

**Important security consideration:** Membership in the `docker` group effectively provides root-level privileges on the host. Only grant this permission to a trusted build agent account. For stronger isolation, consider a dedicated build environment or rootless image-building solution.

---

# `Configure Docker`

## **3. Install Docker Engine on Build Agent**

Perform all commands in this section directly on the **Jenkins Build Agent server**, using the root account.

### **3.1 Check existing Docker installation**

```bash
docker --version
docker info
```

If Docker is not installed, continue.

Check whether Podman or conflicting Docker packages are installed:

```bash
rpm -qa | grep -Ei 'docker|podman|containerd|runc'
```

**Note:** Do not blindly remove Podman or existing container packages on a production server. Check whether other workloads depend on them before making changes.

### **3.2 Configure the official Docker repository**

Install the required repository management package:

```bash
dnf install dnf-plugins-core
```

Add the official Docker repository:

```bash
dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

Refresh repository metadata:

```bash
dnf makecache
```

Verify:

```bash
dnf repolist | grep docker
```

### **3.3 Install Docker Engine and required components**

Execute:

```bash
dnf install -y docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```

**Package purpose:**

| Package               | Purpose                       |
| --------------------- | ----------------------------- |
| docker-ce             | Docker Engine                 |
| docker-ce-cli         | Docker command-line interface |
| containerd.io         | Container runtime             |
| docker-buildx-plugin  | Advanced Docker image builder |
| docker-compose-plugin | Docker Compose support        |

These packages follow Docker's official RHEL installation procedure.


### **3.4 Start and enable Docker service**

```bash
systemctl enable --now docker
```

Verify:

```bash
systemctl status docker
```

Expected:

```plaintext
Active: active (running)
```

Check containerd:

```bash
systemctl status containerd
```

### **3.5 Verify Docker installation**

Check Docker version:

```bash
docker --version
```

Check Buildx:

```bash
docker buildx version
```

Check Compose:

```bash
docker compose version
```

### **3.6 Test Run**

Run a test container:

```bash
docker run hello-world
```

Expected result:

```plaintext
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

`Checkpoint 1` \
Docker Engine is installed, running and capable of pulling and running containers.

---

## **4. Configure Jenkins Agent User for Docker**

Docker is currently accessible through root or sudo. However, Jenkins executes pipeline commands using your existing `jenkins-agent` Linux account.

We need to allow that account to communicate with the Docker daemon.

### **4.1 Verify Docker group**

```bash
getent group docker
```

Expected:

```plaintext
docker:x:...
```

Docker installation normally creates this group.

### **4.2 Add jenkins-agent to Docker group**

Execute:

```bash
usermod -aG docker jenkins-agent
```

Verify:

```bash
id jenkins-agent
```

Expected output should contain:

```plaintext
groups=...,docker
```

### **4.3 Verify Docker access for Jenkins agent user**

Execute:

```bash
su - jenkins-agent
```

Then:

```bash
id
docker version
docker info
```

The Docker client and server information should be displayed without permission errors.

Exit the user session:

```bash
exit
```

### **4.4 Restart Jenkins agent connection**

**Important:** The Jenkins SSH agent process may still have its previous group membership.

After adding `jenkins-agent` to the Docker group:

1. Open Jenkins Dashboard.
2. Navigate to Manage Jenkins → Nodes.
3. Select your existing build agent.
4. Disconnect the agent.
5. Reconnect or relaunch it through SSH.

Alternatively, restart the agent connection from the node management page.

Verify that the agent is Online.

### **4.5 Verify Docker access through Jenkins**

Create a temporary Pipeline job or update your existing test job.

Use:

```groovy
pipeline {
    agent {
        label 'linux-build'
    }

    stages {
        stage('Verify Docker') {
            steps {
                sh '''
                    echo "Hostname:"
                    hostname

                    echo "Current User:"
                    whoami

                    echo "User Groups:"
                    id

                    echo "Docker Version:"
                    docker --version

                    echo "Docker Information:"
                    docker info

                    echo "Docker Images:"
                    docker images
                '''
            }
        }
    }
}
```

Expected:

- Hostname matches your Build Agent.
- Current user is `jenkins-agent`.
- Docker group appears in user groups.
- Docker client and server information is displayed.
- Docker images command executes successfully.


`Checkpoint 2` \
Jenkins can communicate with Docker Engine using the dedicated agent account.

---

# `Configure Workspace Directory`

## **5. Prepare the Build Agent Workspace**

Your existing configuration already uses:

```plaintext
/home/jenkins-agent/workspace
```

Jenkins will use this location for application source code and Docker image build context.

Verify:

```bash
ls -ld /home/jenkins-agent
ls -ld /home/jenkins-agent/workspace
```

Check available disk space:

```bash
df -h
```

Check Docker storage:

```bash
docker info | grep -i "Docker Root Dir"
```

Default Docker image and container storage location:

```plaintext
/var/lib/docker
```

Check its usage:

```bash
du -sh /var/lib/docker
```

**Important:** Docker image layers, build cache and temporary containers can consume considerable disk space. Monitor this directory regularly.

Do not configure automatic deletion of all Docker images or build cache without considering concurrent Jenkins builds and image retention requirements.

---

# `Configure Git`

## **6. Configure Git on Build Agent**

If Git is not already installed:

```bash
dnf install git
```

Verify:

```bash
git --version
```

Check the agent's Git configuration:

```bash
su - jenkins-agent
git config --global --list
```

Jenkins Git credentials should be configured through Jenkins Credentials rather than hardcoding passwords or access tokens on the server.

---

# `Perform Manual Build Test`

## **7. Create a Docker Build Test Application**

Before connecting your actual application repository, let's verify that the Build Agent can build a Docker image.

We will create a small Python application.

### **7.1 Create a test directory**

```bash
mkdir -p /home/jenkins-agent/docker-test
chown -R jenkins-agent:jenkins-agent /home/jenkins-agent/docker-test
```

Switch to the agent user:

```bash
su - jenkins-agent
cd /home/jenkins-agent/docker-test
```

### **7.2 Create app.py**

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Jenkins Docker Build Agent!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### **7.3 Create requirements.txt**

```plaintext
flask
```

### **7.4 Create Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

### **7.5 Create .dockerignore**

```plaintext
.git
.gitignore
__pycache__
*.pyc
.env
.venv
venv
```

The `.dockerignore` file prevents unnecessary files from being sent to the Docker build context.

### **7.6 Verify directory structure**

```bash
ls -la
```

Expected:

```plaintext
docker-test/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

## **8. Perform a Manual Docker Image Build**

Before Jenkins automation, verify that Docker can build an image using the application files.

Execute as `jenkins-agent`:

```bash
cd /home/jenkins-agent/docker-test
```

Build the image:

```bash
docker build -t jenkins-docker-test:1.0 .
```

Check the generated image:

```bash
docker images
```

Expected:

```plaintext
REPOSITORY             TAG       IMAGE ID
jenkins-docker-test    1.0       xxxxxxxxxxxx
```

Run the container:

```bash
docker run -d \
--name jenkins-docker-test \
-p 5000:5000 \
jenkins-docker-test:1.0
```

Check running containers:

```bash
docker ps
```

Test the application:

```bash
curl http://localhost:5000
```

Expected:

```plaintext
Hello from Jenkins Docker Build Agent!
```

Stop and remove the test container:

```bash
docker stop jenkins-docker-test
docker rm jenkins-docker-test
```

`Checkpoint 3` \
The Jenkins agent user can successfully build, run and test a Docker image without root privileges.

---

# `Docker Registry Setup`

## **9. Configure Docker Registry Credentials in Jenkins**

This section is required if you want Jenkins to push generated images to Docker Hub.

For this example, we will use Docker Hub. The same concept applies to Harbor and other private registries, with the appropriate registry URL.

### **9.1 Create a Docker Hub access token**

1. Log in to [Docker Hub](https://hub.docker.com/?utm_source=chatgpt.com).
2. Open Account Settings.
3. Navigate to Personal access tokens.
4. Generate a new access token.
5. Give it the permissions required to push images (Read & Write).
6. Copy the token.

Use an access token rather than your Docker Hub account password.

### **9.2 Add Docker credentials to Jenkins**

Navigate to:

```plaintext
Manage Jenkins
    → Credentials
        → System
            → Global credentials
                → Add Credentials
```

Configure:

| Field       | Value                           |
| ----------- | ------------------------------- |
| Kind        | Username with password          |
| Scope       | Global                          |
| Username    | Your Docker Hub username        |
| Password    | Docker Hub access token         |
| ID          | `dockerhub-credentials`         |
| Description | Docker Hub Registry Credentials |

Save the credentials.

**Security:** Never put Docker Hub credentials directly inside a Jenkinsfile or application repository.

---

## **10. Create Jenkins Pipeline for Docker Image Build**

Now we will automate the manual Docker build process through Jenkins.

### **10.1 Install required Jenkins plugins**

Navigate to:

```plaintext
Manage Jenkins → Plugins → Available plugins
```

Check the following:

| Plugin              | Purpose                  |
| ------------------- | ------------------------ |
| Pipeline            | Pipeline job execution   |
| Git                 | Git repository checkout  |
| Credentials Binding | Secure credential access |

The Docker Pipeline plugin is optional for this approach. We will use the Docker CLI directly through shell commands, so you do not need it just to execute `docker build` and `docker push`.

### **10.2 Create a Pipeline job**

Navigate to:

```plaintext
Jenkins Dashboard → New Item
```

Enter:

```plaintext
Job Name: docker-image-build-test
```

Select:

```plaintext
Pipeline
```

Click OK.

### **10.3 Configure Pipeline script**

For the first test, use the existing local test application directory.

Navigate to the Pipeline section and select:

```plaintext
Definition: Pipeline script
```

Use the following pipeline:

```groovy
pipeline {
    agent {
        label 'linux-build'
    }

    environment {
        IMAGE_NAME = 'jenkins-docker-test'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Verify Build Agent') {
            steps {
                sh '''
                    echo "Build Agent:"
                    hostname

                    echo "Current User:"
                    whoami

                    echo "Docker Version:"
                    docker --version
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('/home/jenkins-agent/docker-test') {
                    sh '''
                        docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    '''
                }
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    docker images ${IMAGE_NAME}
                    docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Build Completed') {
            steps {
                echo 'Docker image successfully built on Jenkins Build Agent.'
            }
        }
    }
}
```

Save the Pipeline.

### **10.4 Execute the Pipeline**

Click:

```plaintext
Build Now
```

Open:

```plaintext
Build History → Build Number → Console Output
```

Expected execution:

**Docker Image Build Pipeline**

Expected result

1. **Verify Build Agent**

   Agent hostname, user and Docker version verified.
2. **Build Docker Image**

   Dockerfile processed and image generated.
3. **Verify Docker Image**

   Image metadata and tag verified.
4. **Build Completed**

   SUCCESS

Verify the image directly on the Build Agent:

```bash
docker images
```

You should see the image tagged with the Jenkins build number.

## **11. Configure Pipeline to Push Images to Docker Hub**

After successfully building the image, we can extend the Pipeline to push it to Docker Hub.

For this example, replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username.

Use this complete Pipeline:

```groovy
pipeline {
    agent {
        label 'linux-build'
    }

    environment {
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/jenkins-docker-test'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout Source') {
            steps {
                dir('/home/jenkins-agent/docker-test') {
                    echo 'Using local test application'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('/home/jenkins-agent/docker-test') {
                    sh '''
                        docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} \
                        -t ${IMAGE_NAME}:latest .
                    '''
                }
            }
        }

        stage('Verify Image') {
            steps {
                sh '''
                    docker images ${IMAGE_NAME}
                    docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        trap 'docker logout || true' EXIT

                        printf '%s' "$DOCKERHUB_PASSWORD" |
                        docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin

                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully built and pushed.'
        }

        failure {
            echo 'Docker image build or push failed. Check Console Output.'
        }
    }
}
```

**What happens during execution?**

| Stage              | Operation                   |
| ------------------ | --------------------------- |
| Checkout Source    | Prepare application source  |
| Build Docker Image | Build image from Dockerfile |
| Verify Image       | Verify generated image      |
| Push Image         | Authenticate and push image |
| Post               | Report pipeline result      |

The generated images will have two tags:

```plaintext
YOUR_DOCKERHUB_USERNAME/jenkins-docker-test:BUILD_NUMBER

YOUR_DOCKERHUB_USERNAME/jenkins-docker-test:latest
```

You can verify the uploaded images in your [Docker Hub repositories](https://hub.docker.com/repositories?utm_source=chatgpt.com).

Jenkins also supports Docker Pipeline methods such as `docker.build()` and `docker.withRegistry()`, but the direct CLI approach above does not require those methods.&#x20;


**Production note:** The example uses a local directory for the first test. For a real application, replace that directory with a Git checkout stage and build from the checked-out repository. Also, avoid having multiple concurrent jobs write to the same local source directory.

---

## **12. Docker Image and Build Cache Management**

Docker builds create image layers and cache data. Over time, these can consume significant disk space.

### **12.1 Check Docker disk usage**

```bash
docker system df
```

For detailed information:

```bash
docker system df -v
```

### **12.2 Remove unused containers**

```bash
docker container prune
```

### **12.3 Remove unused build cache**

```bash
docker builder prune
```

### **12.4 Remove unused images**

```bash
docker image prune
```

**Important:** These cleanup commands should be part of a controlled maintenance process. Do not run `docker system prune -a` blindly on a shared build agent because it can remove images needed by other builds.

---

## **13. Final Verification Checklist**

Use this checklist before declaring the Docker Build Agent ready.

| Task                                     | Requirement |
| ---------------------------------------- | ----------- |
| Docker repository configured             | Required    |
| Docker Engine installed                  | Required    |
| Docker service enabled and running       | Required    |
| Docker CLI installed                     | Required    |
| Docker Buildx installed                  | Required    |
| Jenkins agent added to Docker group      | Required    |
| Jenkins agent SSH connection refreshed   | Required    |
| Docker accessible without sudo           | Required    |
| Git installed                            | Required    |
| Manual Docker image build successful     | Required    |
| Container execution successful           | Required    |
| Jenkins Docker build pipeline successful | Required    |
| Docker Hub credentials configured        | If pushing  |
| Jenkins image push successful            | If pushing  |
| Docker storage monitored                 | Required    |

---

## **14. Final Architecture**

After completing this configuration, your Jenkins environment will have the following responsibilities:

| Component                 | Responsibility                         |
| ------------------------- | -------------------------------------- |
| Jenkins Controller        | Pipeline management and scheduling     |
| Jenkins Build Agent       | Source checkout and Docker image build |
| Docker Engine             | Image creation and container execution |
| Docker Hub / Harbor / ECR | Image storage                          |
| Jenkins Credentials       | Secure registry authentication         |

Your CI/CD workflow will look like this:

**Git Repository**

Application source code + Dockerfile

**Jenkins Controller**

Pipeline trigger and scheduling

**Jenkins Build Agent**

1\. Git Checkout

2\. Docker Build

3\. Image Verification

4\. Docker Push

**Container Registry**

Docker Hub / Harbor / ECR

**Deployment Environment**

Kubernetes / K3s / kubeadm

