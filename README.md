<div align="center">

<img src="assets/profile-banner.svg" width="100%" alt="Ahmed Elsawy — DevOps and DevSecOps" />

<a href="https://www.linkedin.com/in/ahmed-mahmoud-elsawy-b37b31263/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ahmedmahmoudelsawysabra@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/Ahmed-Mahmoud-Elsawy-Sabra"><img src="https://img.shields.io/badge/GitHub-111827?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://drive.google.com/file/d/1QH49ej36xA4Ak6VbkttR3r14etbtS4Zg/view"><img src="https://img.shields.io/badge/Resume-2563EB?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume" /></a>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=A3FF5F&center=true&vCenter=true&width=780&lines=DevOps+Engineering+%7C+Cloud+Infrastructure;DevSecOps+%7C+Automation+%7C+Observability;Kubernetes+Security+Research+Specialization" alt="Animated role lines" />

</div>

---

## ⚡ Engineering Identity

<div align="center">
<img src="assets/engineering-focus.svg" width="100%" alt="Engineering focus areas" />
</div>

I'm focused on building and operating reliable infrastructure through automation, cloud-native platforms, secure delivery practices, and observability.

```yaml
role: DevOps Engineer
focus:
  - Cloud infrastructure and Linux systems
  - CI/CD, Infrastructure as Code, and automation
  - DevSecOps and platform reliability
additional_research_specialization:
  - Kubernetes and cloud-native security
approach: Build it | Automate it | Secure it | Observe it
```

## 🧬 Platform DNA

<div align="center">

**Cloud & Infrastructure**

<img src="https://skillicons.dev/icons?i=aws,terraform,linux,bash,python&theme=dark" alt="AWS, Terraform, Linux, Bash and Python" />

**Containers, Delivery & GitOps**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,ansible,jenkins,githubactions,git,github&theme=dark" alt="Docker, Kubernetes, Ansible, Jenkins, GitHub Actions, Git and GitHub" />

**Applications, Data & Engineering Tools**

<img src="https://skillicons.dev/icons?i=java,spring,postgres,nginx,vscode&theme=dark" alt="Java, Spring, PostgreSQL, Nginx and VS Code" />

**Observability & Platform Tooling**

![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=111111)
![Promtail](https://img.shields.io/badge/Promtail-F5A800?style=flat-square&logo=grafana&logoColor=111111)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=owasp&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white)

</div>

*The icons and badges represent tools used across my engineering work and project environments; they do not imply equal depth of expertise in every tool.*

---

## 🚀 Featured Engineering Work

The projects below highlight infrastructure automation, Linux operations, and backend engineering.

## 🏥 Featured Project: Smart Meds — Cloud Infrastructure & DevOps

A chronic-disease medication distribution platform. The application source is in the `main` branch; the infrastructure automation and Kubernetes deployment work is maintained separately in `ansible-k8s`.

<blockquote>
<strong>My contribution — Cloud, Ansible & Kubernetes</strong>

- Worked on the AWS EC2 environment described by the Ansible inventory: one Kubernetes control-plane node, two worker nodes, and a separate Jenkins host.
- Built and maintained Ansible automation for Linux host preparation, package installation, kernel modules, sysctl, swap, SELinux, firewall rules, and container-runtime configuration.
- Automated Kubernetes cluster provisioning with kubeadm, worker-node joining, and Calico CNI installation.
- Set up the platform deployment path with Helm and Argo CD, including an Argo CD Application tracking the `ansible-k8s` branch.
- Installed and configured the observability and logging stack using Prometheus, Grafana, Loki, and Promtail.
- Contributed to the broader CI/CD and security-tooling setup around the application.
</blockquote>

**Infrastructure & platform:** AWS EC2 · Linux · Ansible · Docker · containerd · Kubernetes · kubeadm · Calico · Helm · Argo CD

**Observability & security toolchain:** Prometheus · Grafana · Loki · Promtail · Jenkins · GitHub Actions · SonarQube · Trivy · OWASP ZAP

<div align="center">

<a href="https://github.com/nhahub/NHA-4-145/tree/ansible-k8s"><img src="https://img.shields.io/badge/Infrastructure_&_Kubernetes-1F6FEB?style=for-the-badge&logo=github&logoColor=white" alt="Infrastructure and Kubernetes branch" /></a>
<a href="https://github.com/nhahub/NHA-4-145/tree/main"><img src="https://img.shields.io/badge/Application_Source-263238?style=for-the-badge&logo=github&logoColor=white" alt="Application source branch" /></a>

</div>

<details>
<summary><strong>⌁ Smart Meds deployment architecture</strong></summary>

```mermaid
flowchart TB
    subgraph AWS["AWS EC2 Environment"]
      J["Jenkins Host"]
      subgraph K8S["Kubernetes Cluster"]
        CP["Control Plane<br/>kubeadm"]
        W1["Worker Node 1"]
        W2["Worker Node 2"]
        CP --- W1
        CP --- W2
        APP["Smart Meds Frontend<br/>Helm Chart"]
        W1 --> APP
        W2 --> APP
        subgraph OBS["Observability"]
          P["Prometheus"]
          G["Grafana"]
          L["Loki"]
          PT["Promtail"]
          PT --> L
          P --> G
          L --> G
        end
      end
    end
    ANS["Ansible Playbooks"] -. "Provision & configure" .-> CP
    ANS -.-> W1
    ANS -.-> W2
    ARGO["Argo CD"] -->|"GitOps sync"| APP
    GH["GitHub: ansible-k8s branch"] --> ARGO
    J -. "CI / delivery tooling" .-> APP
```

</details>

*Repository evidence: the Ansible inventory, Kubernetes setup playbook, Argo CD setup, monitoring playbook, Helm chart, and deployment guide. This describes the configuration in source control, not a claim that the environment is currently running in production.*

<tr>
<td width="50%" valign="top">

### 🌐 Network Infrastructure Automation Lab

A two-site enterprise network lab focused on segmentation, routing, secure management, and repeatable network operations.

- VLANs, 802.1Q trunks, inter-VLAN routing
- OSPF area 0 between HQ and branch
- DHCP, ACL examples, SSH management
- Python + Netmiko for backups, inventory, and reachability checks

**Stack:** Cisco IOS · Python · Netmiko · OSPF · VLANs

<a href="https://github.com/Ahmed-Mahmoud-Elsawy-Sabra/network-infrastructure-automation-lab">↗ Explore repository</a>

</td>
<td width="50%" valign="top">

### 🐧 Linux System Health Monitor

A lightweight Bash-based monitoring utility for tracking essential Linux host resources and recording threshold-based alerts.

- CPU, memory, and disk monitoring
- Configurable utilization thresholds
- Timestamped logs and alert output
- Docker packaging and scheduled Cron execution

**Stack:** Bash · Linux · Docker · Cron

<a href="https://github.com/Ahmed-Mahmoud-Elsawy-Sabra/Linux-System-Health-Monitor">↗ Explore repository</a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏥 Smart Meds — Cloud Infrastructure & DevOps

A chronic-disease medication distribution platform. The application repository contains the patient-facing web interface, while the infrastructure and deployment implementation is maintained in the **`ansible-k8s` branch**.

**My responsibility — Cloud, Ansible & Kubernetes**
- Worked on the AWS EC2-based environment for a Kubernetes cluster with a control-plane node and two worker nodes, plus a Jenkins host defined in the Ansible inventory.
- Owned Ansible automation for host preparation and Kubernetes cluster provisioning: system packages, kernel modules, sysctl, swap, SELinux, firewall configuration, container runtime setup, kubeadm initialization, worker joining, and Calico networking.
- Set up the Kubernetes platform and deployment workflow using Helm and Argo CD.
- Automated the deployment of the Smart Meds application and supporting platform services.
- Installed and configured the monitoring and logging stack: Prometheus, Grafana, Loki, and Promtail.
- Worked with the project’s CI/CD and security-tooling ecosystem.

**Infrastructure & platform stack:** AWS EC2 · Linux · Ansible · Docker · containerd · Kubernetes (kubeadm) · Calico · Helm · Argo CD · Prometheus · Grafana · Loki · Promtail

**Application delivery & security toolchain:** GitHub Actions · Jenkins · SonarQube · Trivy · OWASP ZAP

**Explore the project**
- [Ansible & Kubernetes infrastructure branch](https://github.com/nhahub/NHA-4-145/tree/ansible-k8s) — playbooks, inventory, Helm chart, deployment manifests, and deployment guide.
- [Application branch](https://github.com/nhahub/NHA-4-145/tree/main) — frontend application code.

*The README describes the configuration and automation represented in the repository; it does not claim that every component is currently running in a live production environment.*

</td>
<td width="50%" valign="top">

### 📅 Booking Management System

A backend booking application built with a Java and Spring ecosystem, with persistence, API functionality, tests, and container-ready setup.

- Spring Boot and Java 21
- Spring Data JPA with PostgreSQL / H2
- Pagination, sorting, and caching
- Tests and GitHub Actions workflow

**Stack:** Java · Spring Boot · PostgreSQL · Maven · Docker

<a href="https://github.com/Ahmed-Mahmoud-Elsawy-Sabra/booking-management-system-Public">↗ Explore repository</a>

</td>
</tr>
</table>

<details>
<summary><b>⌁ Explore a network lab topology</b></summary>

The lab models two routed sites with segmented access networks and automated operational checks.

```mermaid
flowchart LR
    subgraph HQ["Headquarters"]
      H1["Users / VLANs"] --> HS["Access & Trunk Switching"]
      HS --> HR["HQ Router"]
    end
    subgraph WAN["Routed WAN"]
      HR <-->|"OSPF Area 0"| BR
    end
    subgraph Branch["Branch Office"]
      BR["Branch Router"] --> BS["Access Switching"]
      BS --> B1["Branch VLANs"]
    end
    AUTO["Python + Netmiko"] -. "Backup / Inventory / Reachability" .-> HR
    AUTO -.-> BR
```
</details>

---

## 🔬 Additional Research Specialization: Kubernetes Security

My additional research specialization is **Kubernetes Security and Cloud-Native Infrastructure Security**, particularly where computer networking, Linux, distributed systems, and cloud infrastructure intersect.

**Research topics**
- Kubernetes network security and NetworkPolicy enforcement
- Cilium and eBPF-based network security
- Hubble-based network observability and traffic analysis
- Kubernetes Zero Trust, micro-segmentation, and workload isolation
- Container and Kubernetes runtime security
- Cloud-native threat detection and monitoring
- Kubernetes security posture and misconfiguration analysis
- Performance and security benchmarking of Kubernetes networking solutions

**Relevant technologies and tools:** Kubernetes · Cilium · eBPF · Hubble · Falco · Kyverno · Trivy · Prometheus · Grafana · Linux Security · Network Policies

**Research objective:** Develop reproducible, experimentally evaluated research projects in Kubernetes and Cloud-Native Security.

*This section describes my research direction; listing a technology here does not imply that every tool is already implemented in a project or mastered.*

---

## 📊 GitHub Signal

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=Ahmed-Mahmoud-Elsawy-Sabra&show_icons=true&hide_border=true&bg_color=0D1722&title_color=A3FF5F&icon_color=35D9E8&text_color=C5D8DF&rank_icon=github" alt="GitHub profile statistics" />
<img height="165" src="https://github-readme-streak-stats.herokuapp.com?user=Ahmed-Mahmoud-Elsawy-Sabra&theme=transparent&hide_border=true&background=0D1722&ring=A3FF5F&fire=35D9E8&currStreakLabel=A3FF5F&sideLabels=C5D8DF&dates=8AA6B2" alt="GitHub contribution streak" />
</div>

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Ahmed-Mahmoud-Elsawy-Sabra&bg_color=0D1722&color=C5D8DF&line=A3FF5F&point=35D9E8&area=true&hide_border=true" width="100%" alt="GitHub activity graph" />
</div>

## 🐍 Contribution Flow

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ahmed-Mahmoud-Elsawy-Sabra/Ahmed-Mahmoud-Elsawy-Sabra/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ahmed-Mahmoud-Elsawy-Sabra/Ahmed-Mahmoud-Elsawy-Sabra/output/github-contribution-grid-snake.svg" />
  <img alt="Animated contribution graph snake" src="https://raw.githubusercontent.com/Ahmed-Mahmoud-Elsawy-Sabra/Ahmed-Mahmoud-Elsawy-Sabra/output/github-contribution-grid-snake.svg" width="100%" />
</picture>
</div>

---

## 🤝 Let’s Build Reliable Systems

<div align="center">

Interested in **Cloud Infrastructure · DevOps · DevSecOps · Kubernetes Security**.

<a href="mailto:ahmedmahmoudelsawysabra@gmail.com"><img src="https://img.shields.io/badge/Let's_Connect-A3FF5F?style=for-the-badge&logo=gmail&logoColor=071521" alt="Let's connect" /></a>

<sub>Automate thoughtfully. Secure continuously. Operate reliably.</sub>

</div>
