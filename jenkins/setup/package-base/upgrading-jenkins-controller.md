# **SOP: Jenkins and Java Upgrade on CentOS Stream 9 / RHEL 9**

**Purpose:** Upgrade the Jenkins controller and build agents to Java 25 and upgrade Jenkins to the latest available version from the configured Jenkins LTS repository.

**Applicable OS:**

- CentOS Stream 9
- Red Hat Enterprise Linux 9
- Rocky Linux 9
- AlmaLinux 9

**Release channel:** Jenkins LTS

**Java upgrade:** Java 21 → Java 25

---

## 1. Verify Current Jenkins and Java Versions

**Check the installed Jenkins version:**

```bash
rpm -q jenkins
```

**Check Jenkins service status:**
```bash
systemctl status jenkins
```

**Check the installed Java version:**

```bash
java -version
```

**Check Java executable location:**

```bash
readlink -f "$(which java)"
```

**Important:** Verify the Java version actually used by Jenkins from:

`Manage Jenkins → System Information → System Properties → java.runtime.version`

The system's default Java version and Jenkins's running Java version may differ.

## 2. Take Jenkins Backup

**Stop Jenkins:**

```bash
systemctl stop jenkins
```

**Verify** that Jenkins has stopped:

```bash
systemctl status jenkins
```

**Back up Jenkins home directory:**

```bash
tar -czvf /backup/jenkins-backup-$(date +%F).tar.gz /var/lib/jenkins
```

**Also back up relevant Jenkins service configuration, if customized:**

```bash
cp -a /etc/sysconfig/jenkins /backup/ 2>/dev/null || true
```

**Verify backup:**

```bash
ls -lh /backup/
```

**Important:** Keep Jenkins stopped during the Java and Jenkins upgrade procedure.

## 3. Verify Jenkins Repository and GPG Configuration

**Check the configured Jenkins repository:**

```bash
dnf repolist | grep jenkins
```

**Check imported GPG keys:**

```bash
rpm -qa gpg-pubkey
```

**If the current Jenkins LTS signing key has not been imported:**

```bash
rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```

> Always import the latest key.

**Check available Jenkins updates:**

```bash
dnf check-update jenkins
```

## 4. Upgrade Java 21 to Java 25
>[!Note]
>Jenkins requires a supported Java runtime to run. `Java 25` is supported starting from `Jenkins LTS 2.541.1`.

### **4.1 Configure the Adoptium repository**

**Setup Repo For CentOS Stream 9 / RHEL 9:**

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

This uses the OS ID automatically (`centos` or `rhel`).

**Refresh repository metadata**

```bash
dnf makecache
```

### 4.2 Install Java 25

**Install the Eclipse Temurin 25 JDK:**

```bash
dnf install temurin-25-jdk
```


**Verify Java 25 Installation**

```bash
java -version
```


### 4.3 Set Java 25 as the Default Java Version

**Check available Java installations:**

```bash
alternatives --display java
```

**Execute:**

```bash
alternatives --config java
```

Select the Java 25 installation from the available options.

**Verify:**

```bash
java -version
```

**Check the Java executable:**

```bash
readlink -f "$(which java)"
```

**If required, configure the Java compiler alternative as well:**

```bash
alternatives --config javac
```

### 4.4 Verify Jenkins Java Configuration

If Jenkins does not use the newly selected default Java, configure its systemd environment.

**Create or edit the Jenkins service override:**

```bash
systemctl edit jenkins
```

- Add the following configuration, replacing the path with the actual Java 25 installation directory:

  ```ini
  [Service]
  Environment="JAVA_HOME=/path/to/java25"
  ```

- Alternatively, configure `JENKINS_JAVA_CMD` to point directly to the Java 25 executable.

- Save and exit.

**Reload systemd configuration:**

```bash
systemctl daemon-reload
```

## 5. Upgrade Java on Jenkins Build Agents

All Jenkins agents must also run a Java version supported by the target Jenkins release.

**Log in to each Linux build agent and verify its current Java version:**

```bash
java -version
```

**Install Java 25:**

```bash
dnf install temurin-25-jdk
```

**Prerequisite:** The Eclipse `Adoptium RPM repository` must be `configured` if the package is not available in the existing repositories.

**Set Java 25 as the default:**

```bash
alternatives --config java
```

**Verify:**

```bash
java -version
```

> Repeat these steps on all Jenkins agents.

**Important:** If an SSH agent has a specific Java executable configured in its launcher settings, verify that it points to Java 25 as well.

## 6. Upgrade Jenkins


>[!TIP]
>After completing the Java upgrade on the controller and agents, verify the Java versions before proceeding.

**Check available Jenkins versions:**

```bash
dnf --showduplicates list jenkins
```

**Upgrade Jenkins to the latest available LTS version:**

```bash
dnf upgrade jenkins
```

**Alternatively if using yum package manager:**

```bash
yum upgrade jenkins
```

**Recommendation:** Use `dnf` on CentOS Stream 9 and RHEL 9.

## 7. Restart Jenkins

**Start Jenkins:**

```bash
systemctl start jenkins
```

**Check service status:**

```bash
systemctl status jenkins
```

**If Jenkins fails to start, check the logs:**

```bash
journalctl -u jenkins -n 100 --no-pager
```

## 8. Verify Jenkins Upgrade

**Check installed Jenkins version:**

```bash
rpm -q jenkins
```

**Check Java version:**

```bash
java -version
```

**Check Jenkins service status:**

```bash
systemctl status jenkins
```

**Check Jenkins logs:**

```bash
journalctl -u jenkins -n 100 --no-pager
```

**Access the Jenkins web interface:**

```text
http://YOUR_SERVER_IP:8080
```

Verify the running Java version from:

`Manage Jenkins → System Information → System Properties → java.runtime.version`

## 9. Verify Jenkins Build Agents

**Open:**

`Manage Jenkins → Nodes`

**Verify that:**

- All build agents are online.
- Agents are connected successfully.
- Agent Java versions are supported.
- Agents can execute builds.

For SSH-launched agents, reconnect the agents if necessary after updating Java.

## 10. Upgrade to a Specific Jenkins Version (Optional)

**To install a particular Jenkins version:**

```bash
dnf install jenkins-2.580.2
```

Replace `2.580.2` with the required version available in the configured repository.

**Check available versions:**

```bash
dnf --showduplicates list jenkins
```

## 11. Final Verification Checklist

- [ ] Current Jenkins version recorded.
- [ ] Jenkins home directory backup completed.
- [ ] Jenkins repository verified.
- [ ] Jenkins GPG key verified.
- [ ] Java 25 installed on the controller.
- [ ] Java 25 configured for Jenkins service.
- [ ] Java 25 installed on all build agents.
- [ ] Jenkins upgraded successfully.
- [ ] Jenkins service started successfully.
- [ ] Jenkins service is active.
- [ ] Jenkins running Java version verified.
- [ ] All build agents are online.
- [ ] Agent Java versions verified.
- [ ] Jenkins web interface accessible.
- [ ] Jobs and plugins verified.
- [ ] Test build executed successfully.

---

## Important Production Notes

1. Always take a complete Jenkins backup before upgrading.
2. Upgrade Java on both the controller and agents before upgrading to a Jenkins release that requires Java 25.
3. Test Java and Jenkins upgrades in a non-production environment first.
4. Ensure installed plugins are compatible with the target Jenkins version and Java runtime.
5. Perform upgrades during a planned maintenance window.
6. Do not manually delete Jenkins workspace, jobs, or plugin directories during an upgrade.
7. Keep the previous Java installation until the upgrade has been verified successfully.
8. Application build JDKs are independent of the Java runtime used by Jenkins. For example, Jenkins can run on Java 25 while a pipeline uses Java 8, 11, 17 or 21 to build an application, provided the build environment and relevant tools support that JDK.
