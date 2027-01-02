# SOP 02: Docker Build Agent Verification

## 1. Objective

To verify that the Docker Build Agent is properly configured and capable of building and running Docker containers using the Jenkins Agent user.

A sample Python Flask application will be used to perform a manual Docker build and container execution test.

## 2. Scope

This SOP covers:

1. Creating a sample application.
2. Preparing the Dockerfile.
3. Configuring `.dockerignore`.
4. Building a Docker image manually.
5. Running a container from the image.
6. Verifying application accessibility.
7. Stopping and removing the test container.

**Out of Scope:**
- Jenkins Pipeline configuration.
- Docker Hub authentication.
- Pushing images to a registry.
- Production application deployment.

## 3. Prerequisites

Before starting, ensure:

- SOP 01 – Docker Build Agent Configuration is completed.
- Docker Engine is installed and running.
- The `jenkins-agent` user has Docker group membership.
- The Jenkins Agent can execute Docker commands.
- Git is installed.
- The Jenkins Agent workspace is available.

## 4. Test Environment

| Component | Configuration |
|---|---|
| Test Application | Python Flask |
| Application File | `app.py` |
| Dependency File | `requirements.txt` |
| Dockerfile | `Dockerfile` |
| Docker Ignore File | `.dockerignore` |
| Test Image | `jenkins-docker-test:1.0` |
| Container Name | `jenkins-docker-test` |
| Application Port | `5000` |
| Host Port | `5000` |
| Test Directory | `/home/jenkins-agent/docker-test` |

## 5. Procedure

### 5.1. Create the Test Application Directory

Log in to the Build Agent and create a dedicated directory for the test application.

```bash
mkdir -p /home/jenkins-agent/docker-test
```

Set the directory ownership:

```bash
chown -R jenkins-agent:jenkins-agent /home/jenkins-agent/docker-test
```

Switch to the Jenkins Agent user:

```bash
su - jenkins-agent
```

Navigate to the test directory:

```bash
cd /home/jenkins-agent/docker-test
```

### 5.2. Create the Python Application

Create the application file:

```bash
vim app.py
```

Add the following code:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Jenkins Docker Build Agent!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**Purpose:**

- Creates a simple Flask web application.
- Listens on port `5000`.
- Returns a response when the root URL is accessed.
- Uses `0.0.0.0` so the application can receive connections from outside the container.

### 5.3. Create the Requirements File

Create the dependency file:

```bash
vim requirements.txt
```

Add:

```text
Flask
```

This file tells pip which Python package must be installed inside the Docker image.

### 5.4. Create the Dockerfile

Create the Dockerfile:

```bash
vim Dockerfile
```

Add:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

**Dockerfile explanation:**

| Instruction | Purpose |
|---|---|
| `FROM` | Uses Python 3.12 slim as the base image. |
| `WORKDIR` | Sets `/app` as the working directory. |
| `COPY requirements.txt` | Copies the dependency file into the image. |
| `RUN pip install` | Installs the required Python package. |
| `COPY app.py` | Copies the application source code. |
| `EXPOSE` | Documents the application's listening port. |
| `CMD` | Starts the Flask application when the container runs. |

### 5.5. Create the Docker Ignore File

Create the `.dockerignore` file:

```bash
vim .dockerignore
```

Add:

```text
.git
.gitignore
__pycache__/
*.pyc
.env
venv/
.venv/
```

**Purpose:**

The `.dockerignore` file prevents unnecessary files from being included in the Docker build context.

This helps reduce build context size and avoids accidentally including local environment files.

### 5.6. Verify the Application Files

Check the directory contents:

```bash
ls -la
```

Expected files:

```text
.dockerignore
Dockerfile
app.py
requirements.txt
```

Review the Dockerfile:

```bash
cat Dockerfile
```

Review the application:

```bash
cat app.py
```

### 5.7. Build the Docker Image

Run the following command from the test application directory:

```bash
docker build -t jenkins-docker-test:1.0 .
```

**Command explanation:**

| Parameter | Purpose |
|---|---|
| `docker build` | Builds a Docker image. |
| `-t` | Assigns a name and tag to the image. |
| `jenkins-docker-test:1.0` | Image name and version tag. |
| `.` | Uses the current directory as the build context. |

Verify that the image was created:

```bash
docker images
```

Or check the specific image:

```bash
docker image inspect jenkins-docker-test:1.0
```

### 5.8. Run the Docker Container

Start a container from the newly built image:

```bash
docker run -d \
  --name jenkins-docker-test \
  -p 5000:5000 \
  jenkins-docker-test:1.0
```

**Command explanation:**

| Parameter | Purpose |
|---|---|
| `-d` | Runs the container in the background. |
| `--name` | Assigns a name to the container. |
| `-p 5000:5000` | Maps host port 5000 to container port 5000. |
| Image name | Specifies the image used to create the container. |

### 5.9. Verify the Container

Check the running container:

```bash
docker ps
```

Check the container logs:

```bash
docker logs jenkins-docker-test
```

Check the container details:

```bash
docker inspect jenkins-docker-test
```

The container should be running without application startup errors.

### 5.10. Test Application Accessibility

Run the following command on the Build Agent:

```bash
curl http://localhost:5000
```

Expected response:

```text
Hello from Jenkins Docker Build Agent!
```

This confirms that:

- The Docker image was built successfully.
- The container started successfully.
- The Flask application is running.
- The host-to-container port mapping works.
- The application is responding to HTTP requests.

If `curl` is not installed, install it using:

```bash
sudo dnf install curl
```

### 5.11. Test Container Restart

Restart the container:

```bash
docker restart jenkins-docker-test
```

Verify its status:

```bash
docker ps
```

Test the application again:

```bash
curl http://localhost:5000
```

The same application response should be returned.

### 5.12. Clean Up the Test Environment

After completing the verification, stop the test container:

```bash
docker stop jenkins-docker-test
```

Remove the container:

```bash
docker rm jenkins-docker-test
```

Remove the test image:

```bash
docker rmi jenkins-docker-test:1.0
```

Verify that the test container and image have been removed:

```bash
docker ps -a
docker images
```

**Note:** These cleanup commands remove only the test container and image. Do not use broad Docker cleanup commands during this verification.

## 6. Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Docker permission denied | Agent user does not have Docker socket access | Verify Docker group membership and reconnect the agent |
| Image build failed | Dockerfile syntax error or package download failure | Review the build output and Dockerfile |
| Container exits immediately | Application startup error | Check `docker logs jenkins-docker-test` |
| Port already in use | Another process is using host port 5000 | Check with `ss -lntp` and select an available host port |
| Connection refused | Container is not running or application failed to start | Check `docker ps` and container logs |
| Unable to download base image | Internet or registry connectivity issue | Check DNS, network connectivity, and Docker Hub access |

## 7. Completion Checklist

- [ ] Test application directory created.
- [ ] Python Flask application created.
- [ ] `requirements.txt` created.
- [ ] Dockerfile created.
- [ ] `.dockerignore` configured.
- [ ] Docker image built successfully.
- [ ] Container started successfully.
- [ ] Container logs verified.
- [ ] Application response verified using curl.
- [ ] Container restart tested.
- [ ] Test container removed.
- [ ] Test image removed.

## 8. Expected Outcome

After completing this SOP, the Jenkins Build Agent should be verified as capable of:

- Accessing the Docker daemon using the `jenkins-agent` account.
- Building Docker images.
- Running containers.
- Mapping host and container ports.
- Executing applications inside containers.
- Verifying container and application status.

**End of SOP 02 – Docker Build Agent Verification**