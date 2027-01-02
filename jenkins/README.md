```
jenkins/
│
├── README.md
│
├── 01-concepts/
│   ├── what-is-build-in-jenkins.md
│   └── jenkins-build-agents-trivy-sonarqube-infrastructure.md
│
├── 02-installation/
│   ├── controller/
│   │   └── jenkins-controller-deployment.md
│   │
│   └── agents/
│       └── jenkins-agents-deployment.md
│
├── 03-configuration/
│   ├── controller/
│   │
│   ├── agents/
│   │
│   └── docker-build-agent/
│       ├── 01-docker-build-agent-configuration.md
│       ├── 02-docker-build-agent-verification.md
│       ├── 03-docker-build-pipeline.md
│       ├── 04-docker-hub-push-pipeline.md
│       └── 05-docker-build-agent-maintenance.md
│
├── 04-integrations/
│   ├── sonarqube/
│   ├── trivy/
│   ├── docker-registry/
│   └── argocd/
│
├── 05-pipelines/
│   ├── pipeline-basics.md
│   ├── declarative-pipeline.md
│   └── scripted-pipeline.md
│
├── 06-operations/
│   ├── upgrading-jenkins-controller.md
│   ├── backup-and-restore.md
│   └── maintenance.md
│
└── 07-troubleshooting/
    ├── controller-issues.md
    ├── agent-connection-issues.md
    └── pipeline-issues.md
```