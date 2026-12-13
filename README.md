![Awesome Remote IDE & Spark Connectivity Banner](assets/banner.svg)

# Awesome-Remote-IDE-Spark-Connectivity 🌟

## Top Remote IDE & Spark Connectivity Ecosystem ☁️⚡

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Development Environments, Remote Spark Access & Self-Hosted Workspaces*  

**Last updated: December 2026** 📅

[![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity/network/members)
[![License](https://img.shields.io/github/license/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity?style=flat-square)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square)](https://github.com/ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity/commits/main)
[![GitHub Followers](https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github)](https://github.com/ishandutta2007)

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Remote IDE & Spark Connectivity**. These tools let developers work in cloud-hosted or remote development environments—connecting local editors to remote compute, running Spark jobs from a laptop, or provisioning full cloud IDEs without managing local dependencies.

**Examples** include Databricks Connect, Coiled, Modal, Anyscale, GitHub Codespaces, Gitpod, Coder, Posit Workbench, JetBrains Gateway, AWS Cloud9, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a strong open-source foundation at the *workspace orchestration* layer. **Coder** is a mature, self-hosted platform for cloud development environments defined in Terraform. **code-server** (not surfaced in results but foundational) provides the VS Code backend that many self-hosted solutions build upon. For Spark connectivity specifically, **Apache Spark Connect** is the open-source protocol that Databricks Connect is built on—but Databricks Connect itself does **not** support connecting to open-source Apache Spark servers. The gap versus SaaS is managed infrastructure and vendor-specific optimizations.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents 📑

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics-)
- [SaaS/Hosted Platforms](#saashosted-platforms-)
- [Open-Source GitHub Projects](#open-source-github-projects-)
- [How to Contribute](#how-to-contribute-)
- [Support](#support-)
- [Star History](#star-history-)
- [Disclaimer](#disclaimer-)

---

## Sector Overview & Market Dynamics 📊

The **Cloud Development Environment (CDE) & Remote IDE market** is estimated at **$2.5–3.5B in 2024**, growing at **25–30% CAGR** driven by developer productivity demands, remote work normalization, and AI-assisted coding. The **Spark/Big Data connectivity segment** adds another **$1.5–2B** (Databricks alone ~$1.6B ARR). The sector is **moderately concentrated** at the enterprise tier (Databricks, GitHub Codespaces, AWS Cloud9 dominate mindshare) but **highly fragmented** in the self-hosted/open-source tier where Coder, Gitpod, Eclipse Che, and Theia compete. No single "winner-take-all" dynamic exists yet—enterprise buyers standardize on one platform, but individual developers and SMBs mix tools freely.

---

## SaaS/Hosted Platforms ☁️

| Product | Company Size (Valuation/Revenue) | Category | Pricing (Starting Tier) | Free Tier / Trial Limits | Key Features |
|---------|----------------------------------|----------|------------------------|-------------------------|--------------|
| **[Databricks Connect](https://docs.databricks.com/dev-tools/databricks-connect/)** | ~$43B valuation, ~$1.6B ARR (2023) | Spark Connectivity | Pay-as-you-go: ~$0.07/DBU (Databricks Unit) | 14-day free trial with limited DBUs; no permanent free tier | Connect local IDEs (VS Code, IntelliJ, PyCharm) to Databricks clusters/serverless; requires Unity Catalog & matching runtime versions; **does NOT support open-source Spark** |
| **[GitHub Codespaces](https://github.com/features/codespaces)** | Part of Microsoft ($3T+ market cap) | Cloud IDE | $0.18/hr (2-core, 8GB RAM); $0.36/hr (4-core, 16GB) | **60 hours/month free** for personal accounts (2-core, 8GB); auto-saves in browser; org policies can override timeouts | Cloud-hosted VS Code tied to GitHub repos; supports web/desktop VS Code, JetBrains IDEs, CLI; auto-save in browser |
| **[AWS Cloud9](https://docs.aws.amazon.com/cloud9/)** | Part of AWS (~$90B+ revenue) | Cloud IDE | EC2 pricing (t3.medium ~$0.0416/hr) + EBS storage | **AWS Free Tier**: 750 hrs/mo t2.micro for 12 months; then pay per EC2 hour | Browser-based IDE with EC2-backed envs; collaborative editing, shared terminals, AWS service integration |
| **[Anyscale](https://www.anyscale.com/)** | ~$1B+ valuation (2021 Series C) | Managed Ray Platform | Contact sales for enterprise pricing; pay-as-you-go on cloud | **Free Anyscale account** with access to dozens of code templates on Anyscale Platform; no time limit | Managed Ray platform; Terraform provider for Ray Serve; AWS/GCP storage buckets; focused on Ray, not Spark |
| **[Modal](https://modal.com/)** | ~$100M+ valuation (2023) | Serverless Compute | Per-second billing: CPU $0.000024/sec, A100 GPU $0.00073/sec | **$30/month free compute credits** (rolls over); no time limit on free tier | Serverless for AI/ML & data; per-second billing; Temporal workers, batch jobs, GPU inference; Python-native, not JVM-based Spark |
| **[Gitpod](https://www.gitpod.io/)** | ~$100M+ valuation | Cloud IDE | Personal: $8/user/mo; Team: $16/user/mo; Enterprise: Custom | **50 hrs/mo free** (Personal); **100 hrs/mo free** (Team); self-hosted: **free forever** | Prebuilds, Docker config, VS Code extensions; Projen's GitpodOptions for ports/tasks/prebuilds |
| **[Coiled](https://docs.coiled.io/)** | ~$100M+ valuation | Managed Dask Clusters | CPU: $0.05/hr; L4 GPU: $0.25/hr; A100: $1.00/hr (after $50/mo Professional) | **30-day trial with $50 credit**; then auto-moves to Professional plan | Managed Dask for Python; API-driven clusters, spot instances, Jupyter integration, bucket mounting |
| **[Posit Workbench](https://docs.posit.co/ide/server-pro/)** | Part of Posit (~$1B+ valuation) | Enterprise Cloud IDE | Contact sales (per-user/year licensing typical) | No permanent free tier; **trial available** on request | Enterprise IDE for data scientists; 4 IDEs (Positron Pro, RStudio Pro, VS Code, JupyterLab); Workbench Jobs for remote clusters |
| **[JetBrains Gateway](https://www.jetbrains.com/help/rider/Remote_development.html)** | Part of JetBrains (~$500M+ revenue) | Remote Dev Launcher | Included with JetBrains IDE subscription (~$89/yr individual, ~$199/yr org) | Free with any active JetBrains IDE subscription; no standalone free tier | Lightweight SSH launcher; downloads backend on remote server; password/key-pair auth, SSH config, heap customization |

> **Sorted by Company Size (Valuation/Revenue) — Descending** 📈

---

## Open-Source GitHub Projects 💻

| Project | GitHub_Stars | Description | License |
|---------|-------|-------------|---------|
| **[microsoft/vscode](https://github.com/microsoft/vscode)** | [![Stars](https://img.shields.io/github/stars/microsoft/vscode?style=social)](https://github.com/microsoft/vscode/stargazers) 195,540 | The foundational VS Code editor; runs locally or via code-server/web; powers Codespaces, Gitpod, Coder, and most cloud IDEs | MIT |
| **[coder/code-server](https://github.com/coder/code-server)** | [![Stars](https://img.shields.io/github/stars/coder/code-server?style=social)](https://github.com/coder/code-server/stargazers) 80,079 | VS Code running on a remote server, accessible through the browser; the building block for many self-hosted IDE solutions | MIT |
| **[apache/spark](https://github.com/apache/spark)** | [![Stars](https://img.shields.io/github/stars/apache/spark?style=social)](https://github.com/apache/spark/stargazers) 44,779 | Unified analytics engine for large-scale data processing; includes **Spark Connect** protocol for remote client-server connectivity | Apache-2.0 |
| **[eclipse-theia/theia](https://github.com/eclipse-theia/theia)** | [![Stars](https://img.shields.io/github/stars/eclipse-theia/theia?style=social)](https://github.com/eclipse-theia/theia/stargazers) 21,822 | Extensible cloud & desktop IDE framework; VS Code-compatible; used by Gitpod, Red Hat CodeReady, and others | EPL-2.0 |
| **[jenkinsci/jenkins](https://github.com/jenkinsci/jenkins)** | [![Stars](https://img.shields.io/github/stars/jenkinsci/jenkins?style=social)](https://github.com/jenkinsci/jenkins/stargazers) 26,847 | Leading automation server; can orchestrate remote dev environments and Spark jobs via pipelines | MIT |
| **[coder/coder](https://github.com/coder/coder)** | [![Stars](https://img.shields.io/github/stars/coder/coder?style=social)](https://github.com/coder/coder/stargazers) 17,635 | Self-hosted platform for cloud dev environments & AI coding agents; Terraform-defined workspaces (EC2, K8s, Docker); WireGuard tunnel; auto-shutdown | Apache-2.0 |
| **[e2b-dev/e2b](https://github.com/e2b-dev/e2b)** | [![Stars](https://img.shields.io/github/stars/e2b-dev/e2b?style=social)](https://github.com/e2b-dev/e2b/stargazers) 15,220 | Secure sandboxed cloud environments for AI agents & code execution; supports Python, JS, R; persistent file system | MIT |
| **[gitpod-io/gitpod](https://github.com/gitpod-io/gitpod)** | [![Stars](https://img.shields.io/github/stars/gitpod-io/gitpod?style=social)](https://github.com/gitpod-io/gitpod/stargazers) 13,806 | Cloud development environments with prebuilds, Docker config, VS Code extensions; self-hostable | AGPL-3.0 |
| **[jupyterhub/jupyterhub](https://github.com/jupyterhub/jupyterhub)** | [![Stars](https://img.shields.io/github/stars/jupyterhub/jupyterhub?style=social)](https://github.com/jupyterhub/jupyterhub/stargazers) 8,371 | Multi-user Jupyter notebook server; provides remote notebook access without full IDE orchestration | BSD-3-Clause |
| **[eclipse/che](https://github.com/eclipse/che)** | [![Stars](https://img.shields.io/github/stars/eclipse/che?style=social)](https://github.com/eclipse/che/stargazers) 7,173 | Kubernetes-native developer workspace server; multi-user, multi-tenant; powers Red Hat CodeReady Workspaces | EPL-2.0 |
| **[gitpod-io/openvscode-server](https://github.com/gitpod-io/openvscode-server)** | [![Stars](https://img.shields.io/github/stars/gitpod-io/openvscode-server?style=social)](https://github.com/gitpod-io/openvscode-server/stargazers) 6,211 | VS Code server fork optimized for remote/cloud; used by Gitpod; lighter than code-server for some use cases | MIT |
| **[footprintai/containarium](https://github.com/footprintai/containarium)** | [![Stars](https://img.shields.io/github/stars/footprintai/containarium?style=social)](https://github.com/footprintai/containarium/stargazers) 325 | Self-hosted LXC/K8s sandbox platform for AI agents & shared dev envs; full Linux OS with systemd, SSH, Docker-in-LXC | Apache-2.0 |
| **[apache/livy](https://github.com/apache/livy)** | [![Stars](https://img.shields.io/github/stars/apache/livy?style=social)](https://github.com/apache/livy/stargazers) 963 | REST interface for Apache Spark; enables remote job submission & management; alternative to Spark Connect for some use cases | Apache-2.0 |

> **Sorted by GitHub_Stars — Descending** ⭐

### Additional Strong Open-Source Options

- **Apache Spark Connect** — The open-source client-server protocol for Spark that Databricks Connect is built upon. While Databricks Connect doesn't support open-source Spark servers, Spark Connect itself is the foundation for custom remote Spark connectivity.
- **JupyterHub** — Multi-user Jupyter notebook server; provides remote notebook access without the full IDE orchestration of Coder.

**Frameworks for building custom systems**: For a **self-hosted cloud IDE platform**, **Coder** is the most mature option—Terraform-defined workspaces, WireGuard connectivity, and AI agent support make it a direct alternative to Codespaces/Gitpod. For **AI agent sandboxes** with persistent Linux environments, **Containarium** offers LXC containers with SSH and MCP-native access. For **Spark connectivity**, the open-source path is **Apache Spark Connect** (the protocol), but note that Databricks Connect is vendor-specific and will not connect to open-source Spark clusters. For **simple remote notebook access**, **JupyterHub** provides multi-user Jupyter without full workspace orchestration.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing, free tier limits, company size, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support ☕

Thank you for checking out this curated list! If you find it helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your own finds
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community!

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Remote-IDE-Spark-Connectivity&type=date&legend=top-left)

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Category spans distinct tools**: Remote IDE platforms (Codespaces, Gitpod, Coder, Posit Workbench) provision development environments. Spark connectivity tools (Databricks Connect) connect local IDEs to remote compute. Cluster managers (Coiled, Anyscale, Modal) orchestrate distributed compute for specific frameworks. These are not interchangeable.
- **Databricks Connect is vendor-locked**: It requires Unity Catalog, matching runtime versions, and explicitly does **not** connect to open-source Apache Spark servers. Organizations seeking Spark connectivity without Databricks should investigate Apache Spark Connect directly.
- **Open-source workspace platforms require infrastructure**: Coder and Containarium are self-hosted—you provide the compute, networking, and operational ownership. Coder uses Terraform for workspace definition, which requires Terraform expertise.
- **Pricing and lifecycle policies vary**: Codespaces has configurable timeouts that organization policies can override; Gitpod supports prebuilds for faster startup; Posit Workbench includes job launching into remote clusters.

---

**Made for developers, platform engineers, and data scientists evaluating remote development and Spark connectivity options.**  

Let's make remote IDE and Spark connectivity more open, self-hostable, and honestly scoped. 🚀
