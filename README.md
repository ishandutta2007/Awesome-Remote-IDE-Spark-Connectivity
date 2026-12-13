# Awesome-Remote-IDE-Spark-Connectivity

# Top Remote IDE & Spark Connectivity Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Development Environments, Remote Spark Access & Self-Hosted Workspaces*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Remote IDE & Spark Connectivity**. These tools let developers work in cloud-hosted or remote development environments—connecting local editors to remote compute, running Spark jobs from a laptop, or provisioning full cloud IDEs without managing local dependencies.

**Examples** include Databricks Connect, Coiled, Modal, Anyscale, GitHub Codespaces, Gitpod, Coder, Posit Workbench, JetBrains Gateway, AWS Cloud9, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a strong open-source foundation at the *workspace orchestration* layer. **Coder** is a mature, self-hosted platform for cloud development environments defined in Terraform . **code-server** (not surfaced in results but foundational) provides the VS Code backend that many self-hosted solutions build upon. For Spark connectivity specifically, **Apache Spark Connect** is the open-source protocol that Databricks Connect is built on—but Databricks Connect itself does **not** support connecting to open-source Spark servers . The gap versus SaaS is managed infrastructure and vendor-specific optimizations.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Connect](https://docs.databricks.com/dev-tools/databricks-connect/)**  
  Client library that lets you connect local IDEs (VS Code, IntelliJ, PyCharm) to Databricks clusters and serverless compute. Requires Unity Catalog, matching Python/JDK versions, and the Databricks Runtime version must be ≥ the Databricks Connect package version. **Explicitly does not support connecting to open-source Apache Spark servers** .

- **[Coiled](https://docs.coiled.io/)**  
  Managed Dask cluster platform for Python data workloads. Provides API-driven cluster creation with spot instance policies, Jupyter server integration, and bucket mounting. Positioned for scaling Python analytics rather than Spark specifically .

- **[Modal](https://modal.com/)**  
  Serverless compute platform for AI/ML and data workloads. Functions run on demand with per-second billing; used for Temporal workers, batch jobs, and GPU inference. Not a Spark platform—Modal functions are Python-native, not JVM-based Spark executors .

- **[Anyscale](https://www.anyscale.com/)**  
  Managed Ray platform. Terraform provider packages local directories into runtime environments for Ray Serve deployments; supports AWS and GCP storage buckets. Focused on Ray, not Spark .

- **[GitHub Codespaces](https://github.com/features/codespaces)**  
  Cloud-hosted VS Code environments tied to GitHub repositories. Lifecycle spans creation to deletion; supports web and desktop VS Code connections, JetBrains IDEs, and CLI. Auto-save in browser; manual commit/push required for persistence. Organization timeout policies can override personal settings .

- **[Gitpod](https://www.gitpod.io/)**  
  Cloud development environments with prebuilds, Docker image configuration, and VS Code extension support. Projen's GitpodOptions exposes configuration for ports, tasks, and prebuilds on GitHub .

- **[Posit Workbench](https://docs.posit.co/ide/server-pro/)**  
  Enterprise cloud development environment for data scientists. Supports four IDEs: Positron Pro, RStudio Pro, VS Code, and JupyterLab. Includes Workbench Jobs for launching into remote/local clusters, concurrent sessions, multiple R/Python versions, and shared resource connections .

- **[JetBrains Gateway](https://www.jetbrains.com/help/rider/Remote_development.html)**  
  Lightweight launcher for remote development via SSH. Downloads backend components on the remote server and opens the project in JetBrains Client. Supports password/key-pair auth, SSH config parsing, and heap size customization .

- **[AWS Cloud9](https://docs.aws.amazon.com/cloud9/)**  
  Browser-based IDE with EC2-backed environments. Includes collaborative editing, shared terminals, and AWS service integration. The extensive user guide covers environment lifecycle, sharing, and toolkit configuration .

## Open-Source GitHub Projects

- **[Coder](https://github.com/coder/coder)**  
  Self-hosted platform for cloud development environments and AI coding agents (Apache 2.0). Workspaces are defined in **Terraform** (EC2 VMs, Kubernetes Pods, Docker Containers), connected via WireGuard tunnel, and auto-shutdown when idle. Includes Coder Agents for running AI coding agents on your infrastructure with centralized model governance, cost tracking, and audit logging. Official VS Code and JetBrains Toolbox integrations, Dev Containers support, and a self-hosted VS Code Extension Marketplace for airgapped networks .

- **[Containarium](https://github.com/footprintai/containarium)**  
  Self-hosted LXC/Kubernetes sandbox platform for AI agents and shared developer environments (Apache 2.0). Each container runs a full Linux OS with systemd, first-class SSH access, and Docker-in-LXC support. Positions itself against Codespaces/Gitpod (vendor-locked, per-hour billed) and Modal/e2b (SaaS-only) by offering persistent, MCP-native Linux boxes on your own infrastructure. Production-deployed on GCP and bare-metal GPU nodes .

### Additional Strong Open-Source Options

- **Apache Spark Connect** — The open-source client-server protocol for Spark that Databricks Connect is built upon. While Databricks Connect doesn't support open-source Spark servers , Spark Connect itself is the foundation for custom remote Spark connectivity.
- **code-server** — Open-source VS Code backend that runs on a remote server and is accessible via browser; the building block for many self-hosted IDE solutions.
- **JupyterHub** — Multi-user Jupyter notebook server; provides remote notebook access without the full IDE orchestration of Coder.

**Frameworks for building custom systems**: For a **self-hosted cloud IDE platform**, **Coder** is the most mature option—Terraform-defined workspaces, WireGuard connectivity, and AI agent support make it a direct alternative to Codespaces/Gitpod . For **AI agent sandboxes** with persistent Linux environments, **Containarium** offers LXC containers with SSH and MCP-native access . For **Spark connectivity**, the open-source path is **Apache Spark Connect** (the protocol), but note that Databricks Connect is vendor-specific and will not connect to open-source Spark clusters . For **simple remote notebook access**, **JupyterHub** provides multi-user Jupyter without full workspace orchestration.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Category spans distinct tools**: Remote IDE platforms (Codespaces, Gitpod, Coder, Posit Workbench) provision development environments. Spark connectivity tools (Databricks Connect) connect local IDEs to remote compute. Cluster managers (Coiled, Anyscale, Modal) orchestrate distributed compute for specific frameworks. These are not interchangeable.
- **Databricks Connect is vendor-locked**: It requires Unity Catalog, matching runtime versions, and explicitly does **not** connect to open-source Apache Spark servers . Organizations seeking Spark connectivity without Databricks should investigate Apache Spark Connect directly.
- **Open-source workspace platforms require infrastructure**: Coder and Containarium are self-hosted—you provide the compute, networking, and operational ownership. Coder uses Terraform for workspace definition, which requires Terraform expertise .
- **Pricing and lifecycle policies vary**: Codespaces has configurable timeouts that organization policies can override ; Gitpod supports prebuilds for faster startup ; Posit Workbench includes job launching into remote clusters .

---

**Made for developers, platform engineers, and data scientists evaluating remote development and Spark connectivity options.**  
Let's make remote IDE and Spark connectivity more open, self-hostable, and honestly scoped.
