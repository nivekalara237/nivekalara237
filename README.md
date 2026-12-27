## Hi, I'm Kevin 👋

**Cloud & DevOps Engineer** based in Île-de-France, France.

I design and operate cloud-native platforms — Kubernetes on-premise, AWS, Infrastructure as Code — and I write the tooling that goes around them in **Go**.

After +6 years building backend systems in Java/Spring Boot, I moved to the platform side. That background is the reason I like building developer tooling: I know what the teams I support actually need from a pipeline, a registry or a CLI.

---

### 🔧 What I'm building

| Project | What it is |
|---|---|
| **[local-registry](https://github.com/nivekalara237/local-registry)** | A self-hosted artifact registry in Go. Serves goreleaser release artifacts — binaries, checksums, metadata, `artifacts.json` — with an upload API. Storage is pluggable behind a driver interface modelled on Kubernetes **CSI**: local filesystem, S3/EFS, Ceph, Azure Blob, FTP. |
| **[localregctl](https://github.com/nivekalara237/localregctl)** | The CLI for `local-registry` — push, list and manage artifacts from a terminal or a CI job. |
| **[sonarbridge-go](https://github.com/nivekalara237/sonarbridge-go)** | Brings SonarQube quality reports into GitLab and GitHub merge requests. Built on a plugin architecture: **HashiCorp go-plugin + gRPC + Protocol Buffers**, each VCS provider running out-of-process. |
| **[ci-bridge-plugin-sdk](https://github.com/nivekalara237/ci-bridge-plugin-sdk)** | The plugin contract for the above — protobuf definitions, generated stubs and capability negotiation — so anyone can add a VCS provider without recompiling the tool. |
| **[ci-bridge-vcs-gitlab](https://github.com/nivekalara237/ci-bridge-vcs-gitlab)** · **[ci-bridge-vcs-github](https://github.com/nivekalara237/ci-bridge-vcs-github)** | Reference provider plugins built on the SDK. |

A common thread: **extension interfaces over hardcoded integrations.** CSI and CNI got that right, and the pattern travels well outside Kubernetes.

---

### 🧰 Stack

**Orchestration & containers** — Kubernetes · Docker · containerd · cri-o · Helm · Kustomize

**Cloud & IaC** — AWS (ECS, Fargate, Lambda, RDS/Aurora, SQS/SNS, IAM) · Terraform · CloudFormation · CDK · Ansible

**CI/CD** — GitLab CI/CD · GitHub Actions · ArgoCD · goreleaser

**Observability** — Prometheus · Grafana · Loki · OpenTelemetry · Micrometer

**Security & quality** — Trivy · Kyverno · Cosign · kube-bench · SonarQube · Keycloak

**Languages** — Go · Java · TypeScript · Bash

---

### 📜 Certifications

**CNCF** — CKA · CKAD · KCSA · KCNA
**AWS** — Solutions Architect – Associate · Cloud Practitioner
**Oracle** — Java SE 8 Programmer

*In progress:* CKS (Certified Kubernetes Security Specialist) · CBA (Certified Backstage Associate)

All verifiable on [Credly](https://www.credly.com/users/kevin-lactio-kemta).

---

### 📫 Elsewhere

[LinkedIn](https://www.linkedin.com/in/kevin-lactio-kemta-64716912b)

Open to Cloud, DevOps and Platform Engineering opportunities.
