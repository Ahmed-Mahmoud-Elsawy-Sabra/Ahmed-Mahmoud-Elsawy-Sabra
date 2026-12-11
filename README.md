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

<img src="https://skillicons.dev/icons?i=aws,azure,gcp,terraform,linux,bash,python&theme=dark" alt="Cloud and infrastructure technologies" />

**Containers, Delivery & GitOps**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,ansible,jenkins,githubactions,git,github&theme=dark" alt="Containers and delivery technologies" />

**Observability, Security & Tooling**

<img src="https://skillicons.dev/icons?i=prometheus,grafana,nginx,vscode&theme=dark" alt="Observability and engineering tools" />

![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=owasp&logoColor=white)
![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elastic&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)

</div>

---

## 🚀 Featured Engineering Work

<table>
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

### 🏥 Smart Meds — Cloud & DevOps Capstone

A chronic-disease medication distribution platform where patients can check medication availability and reserve appointments. The application includes account access, patient profiles, hospital/medicine lookup, appointment booking, and appointment history.

**My responsibility — Cloud & DevOps**
- Took ownership of the cloud environment and Kubernetes deployment work.
- Handled Ansible-based server/configuration automation.
- Set up and installed the supporting DevOps toolchain across the project.
- Worked across container orchestration, deployment, monitoring, logging, and security tooling.

**Project toolchain:** Docker · Kubernetes · Helm · Argo CD · Terraform · Ansible · GitHub Actions · Prometheus · Grafana · ELK · SonarQube · Trivy · OWASP ZAP

**Code:** [Smart Meds application repository](https://github.com/nhahub/NHA-4-145) · *The public repository currently exposes the application-side HTML/CSS/JavaScript; the DevOps/cloud work is described here separately from that frontend code.*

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
