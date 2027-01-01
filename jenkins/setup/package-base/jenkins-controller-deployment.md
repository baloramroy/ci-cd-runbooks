# **SOP: Install Jenkins on CentOS Stream 9 / RHEL 9**

This SOP covers installing **Jenkins LTS (Long-Term Support)** on CentOS 9 using the official Jenkins RPM repository.

The procedure is also applicable to:

- CentOS Stream 9
- Red Hat Enterprise Linux 9 (RHEL 9)
- Rocky Linux 9
- AlmaLinux 9

We will use `dnf`, `systemd`, and the official Jenkins repository.

## **1. Installation prerequisites**

Ensure you have:

- Root or sudo access.
- Internet connectivity.
- A minimum of 2 GB RAM (4 GB or more recommended).
- Port `8080` available for Jenkins.
- Java 21 or another Java version supported by your selected Jenkins release.

## **2. Update the operating system**

**Log in to the server and update packages.**

```bash
dnf clean all
dnf update -y
```

**Check the OS version:**

```bash
cat /etc/os-release
```

**Check available disk space:**

```bash
df -h
```

## **3. Install Java**

### ⬛3.1 `For Java 25 Installation:`

>[!NOTE]
>Jenkins requires a supported Java runtime to run. `Java 25` is supported starting from `Jenkins LTS 2.541.1`.

**Configure the Adoptium repository For CentOS Stream 9 / RHEL 9**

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

**Refresh repository metadata**

```bash
dnf makecache
```

**Install the Eclipse Temurin 25 JDK:**

```bash
dnf install temurin-25-jdk
```


**Verify Java 25 Installation**

```bash
java -version
```


### ⬛3.2 `For Java 21 Installation:`

**Jenkins requires Java to run. Install OpenJDK 21:**

```bash
dnf install java-21-openjdk
```

**Verify Java:**

```bash
java -version
```

**Check the Java executable:**

```bash
which java
readlink -f "$(which java)"
```

## **4. Add the official Jenkins LTS repository**

We will install the **LTS version**, which is preferable for production environments.

**First, download the Jenkins repository configuration:**

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo
```

**Import the current Jenkins repository signing key:**

```bash
rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```

**Refresh the repository cache:**

```bash
dnf clean all
dnf makecache
```

**Verify that the Jenkins repository is configured:**

```bash
dnf repolist | grep -i jenkins
```

You should see the Jenkins stable repository in the output.

**Important:** Jenkins changed its Linux repository signing keys in 2025–2026. Use the `jenkins.io-2026.key` signing key rather than older installation instructions that use `jenkins.io.key`.


## **5. Install Jenkins**

**Install the required dependencies:**

```bash
dnf install fontconfig
```

**Install Jenkins:**

```bash
dnf install jenkins
```

**Reload systemd:**

```bash
systemctl daemon-reload
```

**Verify the installed Jenkins package:**

```bash
rpm -qa | grep -i jenkins
```

## **6. Enable and start Jenkins**

**Enable Jenkins to start automatically after server reboot:**

```bash
systemctl enable jenkins
```

**Start Jenkins:**

```bash
systemctl start jenkins
```

**Check the service status:**

```bash
systemctl status jenkins
```

**Expected status:**

```plaintext
Active: active (running)
```

**Check whether Jenkins is listening on port 8080:**

```bash
ss -tulnp | grep 8080
```

## **7. Configure the firewall**

If `firewalld` is running, allow inbound traffic on port 8080.

**Check firewall status:**

```bash
systemctl status firewalld
```

**Allow Jenkins port:**

```bash
firewall-cmd --permanent --add-port=8080/tcp
```

**Reload firewall rules:**

```bash
firewall-cmd --reload
```

**Verify:**

```bash
firewall-cmd --list-ports
```

Expected output should include:

```plaintext
8080/tcp
```

**Security recommendation:** For a production server, preferably restrict port 8080 to your administrator network or access Jenkins through an HTTPS reverse proxy. Do not expose the Jenkins administration interface directly to the public internet.

## **8. Access Jenkins web interface**

**Open a browser from your workstation:**

```plaintext
http://YOUR_SERVER_IP:8080
```

**For example:**

```plaintext
http://192.168.1.100:8080
```

You should see the Jenkins initial setup page.


### **Retrieve the initial administrator password**

**Run:**

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

> Copy the password and paste it into the Jenkins Unlock page.

### **Install plugins**

After unlocking Jenkins:

1. Select **Install suggested plugins**.
2. Wait for the plugin installation to finish.
3. Create your first administrator account.
4. Configure the Jenkins URL.
5. Click **Start using Jenkins**.

Your Jenkins installation is now ready.


## **9. Verify Jenkins installation**

Run the following commands to verify the installation.

**Check Jenkins service:**

```bash
systemctl is-active jenkins
systemctl is-enabled jenkins
```

**Check Jenkins port:**

```bash
ss -lntp | grep ':8080'
```

**Check Jenkins HTTP response locally:**

```bash
curl -I http://localhost:8080
```

**Check Jenkins logs:**

```bash
journalctl -u jenkins -n 100 --no-pager
```

**Follow live logs:**

```bash
journalctl -u jenkins -f
```

## **10. Important Jenkins directories**

After installation, these are the important directories and files you should know.

| Purpose                | Location                                          |
| ---------------------- | ------------------------------------------------- |
| Jenkins home           | `/var/lib/jenkins`                                |
| Initial admin password | `/var/lib/jenkins/secrets/initialAdminPassword`   |
| Jenkins service        | `jenkins.service`                                 |
| Jenkins logs           | `journalctl -u jenkins`                           |
| Jenkins RPM repository | `/etc/yum.repos.d/jenkins.repo`                   |
| Jenkins configuration  | `/etc/sysconfig/jenkins` (if provided by package) |

The Jenkins home directory contains jobs, plugins, credentials, and other important data. Include it in your backup strategy.

## **11. Jenkins service management commands**

Keep these commands handy for daily administration.

| Operation       | Command                          |
| --------------- | -------------------------------- |
| Start           | `sudo systemctl start jenkins`   |
| Stop            | `sudo systemctl stop jenkins`    |
| Restart         | `sudo systemctl restart jenkins` |
| Status          | `sudo systemctl status jenkins`  |
| Enable at boot  | `sudo systemctl enable jenkins`  |
| Disable at boot | `sudo systemctl disable jenkins` |
| Check logs      | `sudo journalctl -u jenkins -f`  |

## **12. Troubleshooting common issues**

### **Issue 1: Jenkins service fails to start**

**Check:**

```bash
systemctl status jenkins -l
journalctl -xeu jenkins
```

**Verify Java:**

```bash
java -version
```

> Make sure Jenkins is running with a supported Java version.


### **Issue 2: Port 8080 is already in use**

**Check:**

```bash
sudo ss -tulnp | grep ':8080'
```

> If another application is using port 8080, configure Jenkins to use another port through a systemd override.

**Run:**
```bash
systemctl edit jenkins
```

**Add:**

```ini
[Service]
Environment="JENKINS_PORT=8081"
```

**Save and execute:**

```bash
systemctl daemon-reload
systemctl restart jenkins
```

> Allow the new port in the firewall if necessary.

### **Issue 3: Cannot access Jenkins from a browser**

**Check:**

```bash
systemctl status jenkins
firewall-cmd --list-all
ss -tulnp | grep 8080
```

> Also check your network firewall, security groups, or upstream network ACLs.

## **13. Backup recommendation**

Before making major changes or upgrading Jenkins, back up the Jenkins home directory.

**Example:**

```bash
systemctl stop jenkins

tar -czvf /backup/jenkins-backup-$(date +%F).tar.gz \
/var/lib/jenkins

systemctl start jenkins
```

Make sure `/backup` exists and has sufficient storage.

For production, schedule regular backups and store copies outside the Jenkins server.

