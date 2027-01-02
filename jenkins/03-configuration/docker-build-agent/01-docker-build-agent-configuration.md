# SOP 01: Docker Build Agent Configuration

## 1. Objective

To configure the existing Jenkins Build Agent with Docker Engine, Git, and the required workspace permissions so that it can execute Docker image build operations through Jenkins Pipelines.

## 2. Scope

This SOP covers:

1. Docker Engine installation on the Jenkins Build Agent.
2. Docker service configuration and verification.
3. Jenkins Agent user permissions for Docker.
4. Jenkins workspace configuration.
5. Git installation and verification.
6. Final configuration verification.

**Out of Scope:**
- Manual Docker image build and container testing.
- Jenkins Pipeline configuration.
- Docker Hub or private registry authentication.
- Image push and pull operations through Jenkins.
- Docker image cleanup and maintenance.

These activities will be documented in separate SOPs.

## 3. Infrastructure Details

| Component | Configuration |
|---|---|
| Operating System | RHEL 9 / CentOS Stream 9 |
| Host Role | Jenkins Build Agent |
| Agent User | `jenkins-agent` |
| Agent Home | `/home/jenkins-agent` |
| Jenkins Workspace | `/home/jenkins-agent/workspace` |
| Docker Engine | Docker CE |
| Docker Storage | `/var/lib/docker` |
| Git | Git CLI |
| Jenkins Agent Label | `linux-build` |

**Note:** Replace the OS or other values if your actual Build Agent uses a different configuration.

## 4. Prerequisites

Before starting, ensure the following:

- Jenkins Build Agent is already deployed and connected to the Jenkins Controller.
- SSH connectivity between the Jenkins Controller and Build Agent is working.
- The `jenkins-agent` user exists on the Build Agent.
- The user has root or sudo privileges for software installation.
- Internet access is available to download Docker packages.
- Sufficient disk space is available for Docker images and build operations.

## 5. Procedure

### 5.1. Verify the Build Agent Environment

Log in to the Jenkins Build Agent using an administrative account.

Check the operating system:

```bash
cat /etc/os-release
```

Check the hostname:

```bash
hostnamectl
```

Check the Jenkins Agent user:

```bash
id jenkins-agent
```

Verify available disk space:

```bash
df -h
```

Confirm that the agent home directory exists:

```bash
ls -ld /home/jenkins-agent
```

### 5.2. Install Docker Engine

**Step 1: Install required DNF plugins**

```bash
dnf install dnf-plugins-core
```

**Step 2: Add the official Docker repository**

For RHEL 9:

```bash
dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

**Step 3: Refresh the package metadata**

```bash
dnf makecache
```

**Step 4: Install Docker Engine and related components**

```bash
dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Step 5: Enable and start Docker**

```bash
systemctl enable --now docker
```

### 5.3. Verify Docker Installation

Check Docker service status:

```bash
systemctl status docker
```

Check Docker version:

```bash
docker --version
```

Check Docker Buildx:

```bash
docker buildx version
```

Check Docker Compose:

```bash
docker compose version
```

Check Docker information:

```bash
docker info
```

Confirm that the Docker daemon is running before proceeding.


### 5.4 Test Run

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

### 5.4. Configure Docker Permissions for Jenkins Agent

By default, Docker commands require root privileges or access to the Docker socket.

To allow the Jenkins Agent user to execute Docker commands without sudo, add it to the Docker group.

**Step 1: Check whether the Docker group exists**

```bash
getent group docker
```
> Docker installation normally creates this group.

If it does not exist, create it:

```bash
groupadd docker
```

**Step 2: Add the Jenkins Agent user to the Docker group**

```bash
usermod -aG docker jenkins-agent
```

**Step 3: Verify group membership**

```bash
id jenkins-agent
```

The output should include the `docker` group.

**Step 4: Verify Docker access for Jenkins agent user**

```bash
su - jenkins-agent

# Then:
id
docker version
docker info
```

The Docker client and server information should be displayed without permission errors.


**Step 5: Verify Docker socket permissions**

```bash
ls -l /var/run/docker.sock
```

The Docker socket should be accessible to members of the Docker group.

**Important:** Membership in the Docker group effectively grants root-level control over the host. Only trusted users should receive this permission.

### 5.5. Restart Jenkins agent connection

**Important:** The Jenkins SSH agent process may still have its previous group membership.

After adding `jenkins-agent` to the Docker group:

1. Open Jenkins Dashboard.
2. Navigate to Manage Jenkins → Nodes.
3. Select your existing build agent.
4. Disconnect the agent.
5. Reconnect or relaunch it through SSH.

Alternatively, restart the agent connection from the node management page.

Verify that the agent is Online.

### 5.6. Configure Jenkins Workspace

The Jenkins Agent uses its configured remote root directory:

```text
/home/jenkins-agent
```

The default workspace location is:

```text
/home/jenkins-agent/workspace
```

Your existing configuration already uses:

```plaintext
/home/jenkins-agent/workspace
```


**Step 1: Verify the agent home directory**

```bash
ls -ld /home/jenkins-agent
```

**Step 2: Create the workspace directory if it does not exist**

```bash
mkdir -p /home/jenkins-agent/workspace
```

**Step 3: Set ownership**

```bash
chown -R jenkins-agent:jenkins-agent /home/jenkins-agent/workspace
```

**Step 4: Set directory permissions**

```bash
chmod 755 /home/jenkins-agent/workspace
```

**Step 5: Verify permissions**

```bash
ls -ld /home/jenkins-agent/workspace
```

Expected ownership:

```text
jenkins-agent jenkins-agent
```

The Jenkins Agent user must be able to create, modify, and remove files inside its workspace.

**Important:** Docker image layers, build cache and temporary containers can consume considerable disk space. Monitor this directory regularly.

### 5.7. Verify Docker Storage Location

Docker stores images, containers, volumes, and build-related data under:

```text
/var/lib/docker
```

Check the Docker root directory:

```bash
docker info | grep "Docker Root Dir"
```

Check available disk space:

```bash
df -h /var/lib/docker
```

Check current Docker storage usage:

```bash
du -sh /var/lib/docker
```

**Note:** Keep sufficient free disk space for image layers, temporary build files, and container data. Do not change Docker's storage location without a separate storage configuration plan.

### 5.8. Install Git

Git is required by Jenkins to retrieve application source code from repositories.

**Step 1: Install Git**

```bash
dnf install git
```

**Step 2: Verify installation**

```bash
git --version
```

**Step 3: Verify Git is available to the Jenkins Agent user**

```bash
sudo -u jenkins-agent git --version
```

Jenkins repository authentication will be configured separately using Jenkins Credentials.

## 6. Final Verification

Run the following commands to verify the basic configuration:

```bash
systemctl is-active docker

sudo -u jenkins-agent id

sudo -u jenkins-agent docker version

sudo -u jenkins-agent git --version

ls -ld /home/jenkins-agent/workspace

docker info | grep "Docker Root Dir"
```

Expected results:

- Docker service reports `active`.
- The Jenkins Agent user belongs to the Docker group.
- The Jenkins Agent user can access the Docker daemon.
- Git is installed and available.
- The workspace directory exists and is writable by the Jenkins Agent user.
- Docker storage location is correctly identified.

## 7. Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Docker service is inactive | Docker service is stopped or failed | Check `systemctl status docker` and `journalctl -u docker` |
| Permission denied on Docker socket | Agent user lacks Docker group membership | Verify group membership and reconnect the agent |
| Docker command not found | Docker CLI is not installed or PATH issue | Verify Docker package installation |
| Workspace permission denied | Incorrect directory ownership or permissions | Correct ownership of the workspace |
| Docker storage is full | Images, containers, or build cache consume disk space | Review Docker storage usage before cleanup |
| Git command not found | Git is not installed | Install Git using DNF |

## 8. Completion Checklist

- [ ] Docker repository configured.
- [ ] Docker Engine and required plugins installed.
- [ ] Docker service enabled and running.
- [ ] Jenkins Agent user added to Docker group.
- [ ] Jenkins Agent reconnected to apply group membership.
- [ ] Docker access verified using the Jenkins Agent account.
- [ ] Jenkins workspace directory verified.
- [ ] Workspace ownership and permissions configured.
- [ ] Docker storage location verified.
- [ ] Git installed and verified.

**End of SOP 01 – Docker Build Agent Configuration**