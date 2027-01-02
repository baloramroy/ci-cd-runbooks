# **Jenkins Build Agent, SonarQube and Trivy – Infrastructure Architecture**

Good question. This is an important part of understanding how companies design their CI/CD infrastructure.

**No, you don't necessarily need a separate server for every tool.** However, some tools work as centralized services, while others execute directly on Jenkins build agents.

Let's understand how companies typically organize them.

## **1. Understand the role of each tool**

| Tool                | Main responsibility                       | Typical deployment           |
| ------------------- | ----------------------------------------- | ---------------------------- |
| Jenkins Controller  | Manage pipelines and agents               | Dedicated server             |
| Jenkins Build Agent | Compile and build applications            | Dedicated server or VM       |
| Docker Engine       | Build container images                    | Build agent                  |
| SonarQube           | Analyze code quality and vulnerabilities  | Separate server or container |
| Trivy               | Scan images, filesystems and dependencies | Build agent                  |
| Docker Registry     | Store Docker images                       | Separate service/server      |

The important distinction is that **SonarQube is a centralized analysis platform, whereas Trivy is primarily a scanning tool that can execute as a command-line utility.**

## **2. Typical enterprise CI/CD architecture**

A common architecture looks like this:

**Git Repository**

GitHub / GitLab / Bitbucket

**Jenkins Controller**

Pipeline orchestration and job scheduling

**Jenkins Build Agent**

- Git checkout
- Maven compilation
- Unit testing
- Docker image building
- Trivy scanning

  Sends source analysis to SonarQube

**SonarQube Server**

Code quality analysis, dashboards and quality gates

**Docker Registry**

Stores approved container images

**Deployment Environment**

Kubernetes / Docker / Application servers

## **3. Do you need a separate SonarQube server?**

**In a production environment, generally yes.**

SonarQube is a server application that provides a centralized platform for code analysis.

It contains:

- Web interface and dashboards.
- Analysis processing engine.
- Database for storing analysis results.
- Quality profiles and quality gates.
- Security vulnerability and code-quality reports.

For example:

You can install SonarQube on:

- A dedicated Linux VM.
- A Docker container on a suitable host.
- A Kubernetes cluster.

The Jenkins build agent does not need a full SonarQube server installed.

Instead, the agent needs a SonarScanner (or appropriate Maven scanner integration) to submit analysis to the SonarQube server.

**Example workflow:**

```plaintext
Jenkins Agent
     |
     |-- Checkout source code
     |
     |-- Maven compile
     |
     |-- Run unit tests
     |
     |-- SonarScanner analysis
     |
     `-- Send analysis results
               |
               v
         SonarQube Server
               |
               |-- Process analysis
               |-- Generate reports
               `-- Evaluate Quality Gate
```

Jenkins can then wait for the SonarQube Quality Gate result and stop the pipeline if it fails.

## **4. Do you need a separate Trivy server?**

Usually no

Trivy is different from SonarQube.

Trivy is a vulnerability scanner developed by Aqua Security. It can run directly on your Jenkins build agent.

You can install its CLI on the agent:

```bash
trivy --version
```

Then Jenkins can execute different scanning operations.

| Scan type          | Example command              |
| ------------------ | ---------------------------- |
| Filesystem scan    | `trivy fs .`                 |
| Docker image scan  | `trivy image myapp:1.0`      |
| Repository scan    | `trivy repo .`               |
| Configuration scan | `trivy config .`             |
| Dependency scan    | `trivy fs --scanners vuln .` |

For example, after building a Docker image:

```bash
trivy image --severity HIGH,CRITICAL myapp:1.0
```

Trivy checks the image for known vulnerabilities in operating system packages and application dependencies.



Trivy can also generate reports in JSON, SARIF and other formats.

**How does it work?**

```plaintext
Jenkins Build Agent
       |
       |-- Docker image built
       |
       |-- Execute Trivy scanner
       |
       |-- Check vulnerability database
       |
       |-- Identify vulnerable packages
       |
       `-- Generate scan report
```

Trivy downloads and maintains vulnerability database information. It doesn't need a dedicated scanning server for this standard workflow.

For larger organizations, centralized security platforms and shared scanning infrastructure are also possible, but they are not prerequisites for Trivy.

## **5. How companies organize their infrastructure**

Here are three common infrastructure approaches.

### **Architecture A: Small environment / Learning lab**

You can run almost everything with two or three VMs.

**VM 1 – Jenkins Controller**

\- Jenkins

**VM 2 – Build Agent**

- JDK
- Maven
- Docker
- Trivy
- SonarScanner

**VM 3 – SonarQube**

- SonarQube Server
- Database

### **Architecture B: Medium-sized organization**

Separate infrastructure according to workload and responsibility.

| Server   | Installed components          |
| -------- | ----------------------------- |
| Server 1 | Jenkins Controller            |
| Server 2 | Jenkins Agent – Java builds   |
| Server 3 | Jenkins Agent – Docker builds |
| Server 4 | SonarQube + Database          |
| Server 5 | Docker Registry / Harbor      |

Trivy can be installed on both build agents if both need scanning capabilities.

### **Architecture C: Large enterprise environment**

Companies may use:

- Multiple Jenkins controllers or controller instances.
- Multiple dynamic build agents.
- Kubernetes-based Jenkins agents.
- Centralized SonarQube infrastructure.
- Centralized artifact and container registries.
- Security scanning integrated into CI/CD.
- Dedicated monitoring and logging infrastructure.

The infrastructure is separated based on workload, availability, scalability and security requirements.

## **6. How everything works together in a real pipeline**

This is probably the most important part to understand.

## **Example DevSecOps pipeline**

1. **Git checkout**

   Download application source code.
2. **Compile application**

   Maven compiles Java source code.
3. **Automated testing**

   JUnit executes test cases.
4. **Code quality scanning**

   SonarScanner submits analysis to SonarQube.
5. **Quality Gate**

   Jenkins checks whether SonarQube approves the analysis.
6. **Docker image build**

   Docker builds the application image.
7. **Vulnerability scanning**

   Trivy scans the generated Docker image.
8. **Push to registry**

   Push approved images to Harbor or Docker Hub.
9. **Deployment**

   Deploy the image to Kubernetes or another environment.

## **7. My recommendation for understanding the infrastructure**

Think about the tools in two categories:

**Centralized services**

These generally run continuously and provide services to Jenkins and other systems.

- Jenkins Controller
- SonarQube Server
- Docker Registry
- SonarQube Database

**Build-agent tools**

These execute during pipeline builds.

- Git
- JDK
- Maven / Gradle
- Docker CLI and Engine
- SonarScanner
- Trivy

One final thing: you don't have to create a new VM for every tool. A tool can run on an existing server or inside a container, provided its resource, security and operational requirements are met.

**For learning Jenkins infrastructure, I would suggest starting with three VMs:**

1. Jenkins Controller.
2. Jenkins Build Agent (JDK, Maven, Docker and Trivy).
3. SonarQube Server (with its database).

This setup will let you understand most of the important CI/CD and DevSecOps integration concepts without building an unnecessarily complicated infrastructure.