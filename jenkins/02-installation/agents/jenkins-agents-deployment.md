# SOP: Jenkins Build Agent Setup and Configuration

Your intended architecture is:

- **Jenkins Controller:** Manages Jenkins, jobs, pipelines, configurations and scheduling.
- **Jenkins Build Agent:** Executes builds, automated tests and other pipeline tasks.
- **Controller should not execute builds.** All build workloads should run on agents.

We'll use the SSH launch method for Linux agents. It is a straightforward approach for a Linux-based Jenkins environment.

## Recommended architecture

Linux / CentOS Stream 9

## 1. Objective

Configure a separate Linux server as a Jenkins Build Agent so that Jenkins Controller can delegate build and test workloads to the agent.

## 2. Architecture

**Jenkins Controller**

- Jenkins LTS · Java 21,25 · Port 8080
- Management and scheduling only
- SSH connection · Port 22

**Jenkins Build Agent**

- Linux · Java 21,25 · Build tools
- Build and test execution
- Source code checkout, compilation, testing and artifact generation happen on the agent.

## 3. Prerequisites

| Component | Requirement |
| --- | --- |
| Controller | Jenkins LTS installed |
| Controller OS | CentOS Stream 9 |
| Controller Java | Java 21,25 |
| Agent OS | CentOS Stream 9 / RHEL 9 |
| Agent Java | Java 21,25 |
| Connection | SSH (TCP 22) |
| Jenkins web | TCP 8080, restricted access |

**Important:** Java is required on the agent because Jenkins uses Java to run the agent process. The agent does not need a separate Jenkins controller installation.

## 4. Prepare the Build Agent Server

Perform the following steps on the separate build agent server.

### 4.1 Install Java and required packages

### ⬛ `For Java21`

- **For Java-based builds, install the JDK:**

	```bash
	dnf install java-21-openjdk java-21-openjdk-devel
	```

- **Verify Java:**

	```bash
	java -version
	javac -version
	```

**Note:**

- `java-21-openjdk` provides the Java runtime.
- `java-21-openjdk-devel` provides development tools such as `javac`, needed for Java compilation.
- `Maven`, `Gradle`, `Docker` and other build tools should be installed according to the applications being built.

##

### ⬛ `For java25`

>[!NOTE]
>Jenkins requires a supported Java runtime to run. `Java 25` is supported starting from `Jenkins LTS 2.541.1`.

- **Configure the Adoptium repository For CentOS Stream 9 / RHEL 9**

	```bash
	tee /etc/yum.repos.d/adoptium.repo <<'EOF'
	[Adoptium]
	name=Adoptium
	baseurl=https://packages.adoptium.net/artifactory/rpm/${ID}/$releasever/$basearch
	enabled=1
	gpgcheck=1
	gpgkey=https://packages.adoptium.net/artifactory/api/gpg/key/public
	EOF
	```

	- Replace the ID variable with (`centos` or `rhel`).

- **Refresh repository metadata**

	```bash
	dnf makecache
	```

- **Install the Eclipse Temurin 25 JDK:**

	```bash
	dnf install temurin-25-jdk
	```

- **Verify Java 25 Installation**

	```bash
	java -version
	```

##

### 4.2 Create a dedicated `jenkins-agent` user on Jenkins Agents Server

⬛ **On Jenkins Agents**

- **Create agent user First**

	```bash
	useradd -m -s /bin/bash jenkins-agent
	```

- **Create the agent workspace:**

	```bash
	mkdir -p /home/jenkins-agent/workspace
	chown -R jenkins-agent:jenkins-agent /home/jenkins-agent
	```

- **Verify the user:**

	```bash
	id jenkins-agent
	ls -ld /home/jenkins-agent
	```

## 5. Configure SSH access on Jenkins Controller

### **5.1 On Jenkin Controller**

`The Jenkins controller will connect to the agent using SSH public-key authentication.`


- **Create the SSH directory, Run as root:**

	```bash
	mkdir -p /var/lib/jenkins/.ssh
	chown jenkins:jenkins /var/lib/jenkins/.ssh
	chmod 700 /var/lib/jenkins/.ssh
	```

- **Generate SSH key for Jenkins**

	```bash
	sudo -u jenkins ssh-keygen -t ed25519 -C "jenkins@jenkins-master" -f /var/lib/jenkins/.ssh/id_ed25519
	```

>[!IMPORTANT]
>When **prompted** for a **passphrase**, press Enter twice if you need non-interactive SSH authentication for Jenkins jobs.


- **Set correct permissions**

	```bash
	chown -R jenkins:jenkins /var/lib/jenkins/.ssh
	chmod 700 /var/lib/jenkins/.ssh
	chmod 600 /var/lib/jenkins/.ssh/id_ed25519
	chmod 644 /var/lib/jenkins/.ssh/id_ed25519.pub
	```

- **Display the public key**

	```bash
	cat /var/lib/jenkins/.ssh/id_ed25519.pub
	```
	> Copy the public key.


>[!IMPORTANT]
>Never share your private key (id_ed25519).

##

### **5.2 On Jenkins Agents**

- **Create `.ssh` folder and make `authorized_keys` file:**

	```bash
	mkdir -p /home/jenkins-agent/.ssh
	vim /home/jenkins-agent/.ssh/authorized_keys
	```
	> Paste the public key and save.


- **Set the correct permissions:**

	```bash
	chown -R jenkins-agent:jenkins-agent /home/jenkins-agent/.ssh
	chmod 700 /home/jenkins-agent/.ssh
	chmod 600 /home/jenkins-agent/.ssh/authorized_keys
	```

##

### **5.3 Verify SSH connectivity**

- **From the Jenkins controller:**

	```bash
	sudo -u jenkins ssh -i /var/lib/jenkins/.ssh/id_ed25519 jenkins-agent@AGENT_IP
	```

	- Replace `AGENT_IP` with the actual build agent IP address.

  - If the connection succeeds without a password prompt (other than the key's passphrase, if configured), SSH authentication is working.

- Verify that:

	- TCP port 22 is reachable from the controller.
	- The agent's SSH service is running.
	- Public-key authentication is working.
	- The agent user can access its home directory.

**Security:** Restrict SSH access to the controller's IP using the firewall or network ACL. Verify the agent's SSH host-key fingerprint before trusting it.

## 6. Configure Jenkins Controller

Perform the following steps in the `Jenkins web interface`.

##

### 6.1 Install SSH Build Agents plugin

- **Navigate to:**
  
	`Manage Jenkins → Plugins → Installed plugins`

- **Search for:**

	`SSH Build Agents`

- **Install the plugin** if it is not already installed.

##

### 6.2 Add SSH credentials

- **Navigate to:**

	`Manage Jenkins → Credentials → System → Global credentials`

- Select **Add Credentials**.

	**Configure:**

	| Field | Value |
	| --- | --- |
	| Kind | SSH Username with private key |
	| Scope | Global (Jenkins, nodes, items, etc) |
	| ID | `jenkins-agent-ssh` |
	| Description | Jenkins Build Agent SSH |
	| Username | `jenkins-agent` |
	| Private Key | Enter directly |
	| Passphrase | Your SSH key passphrase |

- **To obtain the private key:**

	```bash
	cat /var/lib/jenkins/.ssh/id_ed25519
	```

	- Copy its contents into the Private Key field.
	- Save the credentials.

>[!IMPORTANT]
>Never copy the `private key` to the agent. Only the public key belongs in the agent's `authorized_keys` file.

##

### 6.3 Add a new Jenkins node

- **Navigate to:**

	`Manage Jenkins → Nodes → New Node`

- **Enter:**

	```text
	Node name: linux-build-agent-01
	```

- **Select:**

	`Permanent Agent`

  - Click Create.

- **Configure the following:**

	| Configuration | Value |
	| --- | --- |
	| Name | `jenkins-build01` |
	| Description | Linux Build Agent |
	| Number of executors | `2` |
	| Remote root directory | `/home/jenkins-agent` |
	| Labels | `linux-build` |
	| Usage | Only build jobs with label expressions matching this node |
	| Launch method | Launch agents via SSH |
	| Host | `AGENT_IP` |
	| Credentials | `jenkins-agent` Created perviously |
	| Host Key Verification Strategy | Known hosts file Verification Strategy |
	| Availability | Keep this agent online as much as possible |


  - Save the configuration.

- `Executor count 2` is an initial example. Adjust it according to the `agent's CPU, RAM` and build workload.

##

### 6.4 Configure SSH host-key verification

Before connecting, verify the agent's **SSH host-key fingerprint** through a trusted channel.

- **Add its verified host key to the Jenkins service user's known-hosts file:**

	```bash
	sudo -u jenkins ssh-keyscan -H AGENT_IP >> /var/lib/jenkins/.ssh/known_hosts
	```

- **Ensure permissions:**

	```bash
	chown jenkins:jenkins /var/lib/jenkins/.ssh/known_hosts
	chmod 600 /var/lib/jenkins/.ssh/known_hosts
	```

- This allows Jenkins to verify the agent's identity during SSH connections.

##

### 6.5 Verify agent connection

- **Navigate to:**

	`Manage Jenkins → Nodes → jenkins-build01`

- Check the agent status.
- Expected status: **Online**
- If the agent is `offline`, check its `node log` for SSH authentication, Java, network or host-key verification errors.

## 7. Disable Build Execution on Controller

Since the requirement is to use **agents exclusively** for builds, **disable executors** on the Jenkins controller.

- **Navigate to:**

	`Manage Jenkins → Nodes → Built-In Node → Configure`

- **Change:**

	| Setting | Value |
	| --- | --- |
	| Number of executors | `0` |

	- Save the configuration.

- **Controller build execution disabled**

- The controller will now manage jobs and schedule workloads, while the agents execute the assigned tasks.

- This is also the recommended Jenkins configuration for avoiding resource contention on the controller.

## 8. Test Build Agent Execution

### Create a test Pipeline job.

- **Navigate to:**

	`Jenkins Dashboard → New Item → Pipeline`

- **Enter a job name:**

	```text
	test-linux-build-agent
	```

- **Use the following Pipeline script:**

	```groovy
	pipeline {
		agent {
			label 'linux-build'
		}

		stages {
			stage('Verify Agent') {
				steps {
					sh '''
						echo "Build execution verification"
						echo "Hostname:"
						hostname

						echo "Jenkins Node:"
						echo $NODE_NAME

						echo "Java Version:"
						java -version

						echo "Current Directory:"
						pwd
					'''
				}
			}
		}
	}
	```

- Save and select **Build Now**.

### Expected results

In the Console Output, verify:

- Hostname matches the build agent server.
- Jenkins node name is `linux-build-agent-01`.
- Java version is displayed.
- Workspace is located on the agent.
- Build completes successfully.

If these conditions are satisfied, the build agent is working correctly.

## 9. Final Verification Checklist

| Task | Status | Requirement |
| --- | --- | --- |
| Java 21 installed on agent | [ ] | Required |
| SSH service running | [ ] | Required |
| Dedicated agent user created | [ ] | Required |
| SSH public-key authentication configured | [ ] | Required |
| SSH credentials added to Jenkins | [ ] | Required |
| Jenkins agent node created | [ ] | Required |
| Agent status Online | [ ] | Required |
| Controller executors set to 0 | [ ] | Required |
| Test Pipeline executed on agent | [ ] | Required |

## 10. Important Production Considerations

1. Never use root as the Jenkins agent user.
2. Keep controller and agent SSH access restricted.
3. Use separate agents for different build environments when necessary.
4. Install build tools on agents, not on the controller.
5. Monitor agent CPU, memory and disk utilization.
6. Configure agent executors according to available resources.
7. Keep build artifacts in an artifact repository or another appropriate storage location rather than relying only on agent workspaces.

