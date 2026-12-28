# **SOP: Jenkins Upgrade on CentOS Stream 9 / RHEL 9**

**Purpose:** Upgrade Jenkins to the latest available version from the configured Jenkins LTS repository.

**Applicable OS:**

- CentOS Stream 9
- Red Hat Enterprise Linux 9
- Rocky Linux 9
- AlmaLinux 9

**Release channel:** Jenkins LTS

## **1. Verify current Jenkins version**

Check the currently installed Jenkins version:

```bash
rpm -q jenkins
```

Check Jenkins service status:

```bash
systemctl status jenkins
```

## **2. Take Jenkins backup**

Stop Jenkins:

```bash
systemctl stop jenkins
```

Back up Jenkins home directory:

```bash
sudo tar -czvf /backup/jenkins-backup-$(date +%F).tar.gz /var/lib/jenkins
```

Start Jenkins:

```bash
sudo systemctl start jenkins
```

Verify backup file:

```bash
ls -lh /backup/
```

## **3. Verification Prerequisites**


### **Verify Jenkins repository and GPG configuration**

Check repository:

```bash
dnf repolist | grep jenkins
```

Check imported Jenkins GPG keys:

```bash
rpm -qa gpg-pubkey
```

If the current Jenkins LTS signing key has not been imported, execute:

```bash
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```

### **Check available Jenkins updates**

```bash
dnf check-update jenkins
```

This checks whether a newer Jenkins package is available in the configured repository.


## **4. Upgrade Jenkins**

For CentOS Stream 9 / RHEL 9, execute:

```bash
dnf upgrade jenkins
```

Alternatively, on RHEL-based systems, the official documentation also provides:

```bash
yum upgrade jenkins
```

**Recommendation:** Use `dnf` on CentOS Stream 9.

## **5. Restart Jenkins**

```bash
systemctl restart jenkins
```

## **6. Verify Jenkins upgrade**

Check service status:

```bash
systemctl status jenkins
```

Check installed Jenkins version:

```bash
rpm -q jenkins
```

Check Jenkins logs:

```bash
journalctl -u jenkins -n 100 --no-pager
```

Check Jenkins web interface:

```plaintext
http://YOUR_SERVER_IP:8080
```

## **7. Upgrade to a specific Jenkins version (Optional)**

If you want to install a particular version instead of the latest available version:

```bash
dnf install jenkins-2.580.2
```

Replace `2.580.2` with the required version available in your configured repository.

Check available versions:

```bash
dnf --showduplicates list jenkins
```

## **8. Final verification checklist**

- Jenkins backup completed.
- Current Jenkins version recorded.
- Jenkins package upgraded successfully.
- Jenkins service restarted successfully.
- Jenkins service is active.
- New Jenkins version verified.
- Jenkins web interface accessible.
- Jobs and plugins verified.

**Important production notes:**

1. Always take a backup of `/var/lib/jenkins` before upgrading.
2. Ensure the installed Java version is supported by the target Jenkins release.
3. Review plugin compatibility after upgrading.
4. Upgrade during a planned maintenance window.
5. Do not manually delete Jenkins workspace, jobs, or plugin directories during an upgrade.
