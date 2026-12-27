# Hi, I'm Mohamed Gamal Nasser 👋

### Systems & Cloud Engineer | DevOps | Platform Engineering

**Linux • Windows Server • AWS • Azure • OpenShift • Kubernetes • Terraform • Ansible • Docker • CI/CD • GitOps**

I build and automate reliable, scalable, and secure infrastructure across cloud, Linux, Windows, and virtualized environments, with a focus on system administration, infrastructure automation, containerization, platform engineering, CI/CD, and monitoring.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Gamal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-gamal546)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:m.nasser5466@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-mohamedgamal546-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mohamedgamal546)

📍 Cairo, Egypt

---

## 👨‍💻 About Me

I'm a **Linux Systems & Cloud Engineer** with a background in Electronics & Communications Engineering and technical training through **ITI – MCIT** and **NTI**.

My technical focus is building, configuring, automating, and maintaining IT infrastructure across cloud and virtualized environments.

I work across the infrastructure lifecycle:

**Design → Provision → Configure → Deploy → Automate → Monitor → Troubleshoot**

My main areas of interest and hands-on project experience include:

- 🐧 Linux & Windows System Administration
- ☁️ Cloud Infrastructure — AWS, GCP, Azure, Huawei Cloud
- 🏗️ Infrastructure as Code — Terraform
- ⚙️ Configuration Management & Automation — Ansible, Bash, Python
- 🐳 Containerization — Docker, Docker Compose
- ☸️ Container Orchestration — Kubernetes, Red Hat OpenShift, Helm
- 🔄 CI/CD & GitOps — Jenkins, GitHub Actions, Tekton, Argo CD
- 📊 Monitoring & Observability — Prometheus, Grafana, Zabbix
- 🖥️ Virtualization — VMware vSphere
- 🌐 Networking — TCP/IP, DNS, DHCP, Routing & Switching
- 🗄️ Database Administration — MySQL, SQL, PL/SQL, Backup & Recovery

---

# 🚀 Featured Projects

## 🏢 1. Enterprise OpenShift Platform | DevSecOps & Platform Engineering

[**View Project →**](https://github.com/mohamedgamal546/openshift-enterprise-platform)

`Red Hat OpenShift` `Kubernetes` `Tekton` `FastAPI` `Python` `GitHub Webhooks` `RBAC` `Apache` `UBI 9` `pytest`

An enterprise-style Platform Engineering project built on **Red Hat OpenShift Developer Sandbox**, combining application deployment, live infrastructure monitoring, automated CI/CD, and secure webhook-driven deployments.

### Architecture

```text
                   GitHub Repository
                          │
                          ▼
                    GitHub Webhook
                          │
                          ▼
                FastAPI Webhook Receiver
                          │
                   HMAC-SHA256
                   Authentication
                          │
                          ▼
                  Tekton PipelineRun
                          │
                          ▼
                   Git Checkout
                  Commit Verification
                          │
                          ▼
                 OpenShift BuildConfig
                          │
                          ▼
                Internal Image Registry
                          │
                          ▼
                 Frontend Deployment
                          │
                          ▼
                 Enterprise Dashboard
                          │
                          ▼
                  FastAPI Backend
                          │
                          ▼
              Kubernetes / OpenShift APIs
                          │
                          ▼
                Live Resource Metrics
```

### Engineering Highlights

- Designed and deployed a live enterprise dashboard on Red Hat OpenShift.
- Integrated FastAPI with Kubernetes and OpenShift APIs to monitor workloads, deployments, services, routes, and resource utilization.
- Implemented automated CI/CD using Tekton Pipelines and OpenShift BuildConfig.
- Integrated GitHub Webhooks for secure, commit-specific deployment automation.
- Implemented HMAC-SHA256 authentication, repository and branch validation, and duplicate delivery protection.
- Automated frontend image builds, image publishing, deployment updates, and rollout verification.
- Applied least-privilege RBAC, dedicated ServiceAccounts, and restricted permissions.
- Hardened containers using non-root execution, disabled privilege escalation, dropped Linux capabilities, and RuntimeDefault seccomp.
- Implemented automated testing using pytest, achieving **29 passing tests**.

**Key Technologies:** OpenShift • Kubernetes • Tekton • FastAPI • Python • GitHub Webhooks • RBAC • Container Security • pytest

**Environment Scope:** Hands-on portfolio project deployed on OpenShift Developer Sandbox; not a production environment.

---

## ☁️ 2. Highly Available 3-Tier AWS Infrastructure | Terraform, Ansible, Docker

[**View Project →**](https://github.com/mohamedgamal546/Highly-Available-3-Tier-AWS-Infrastructure-)

`AWS` `Terraform` `Ansible` `Docker` `ECR` `EC2` `ALB` `RDS Multi-AZ` `SSM` `IAM` `Secrets Manager` `GitHub Actions`

A production-style, highly available **3-tier AWS architecture** designed around infrastructure automation, scalability, secure operations, and fault tolerance.

### Architecture

```text
                         Internet
                            │
                            ▼
                 Application Load Balancer
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
              EC2 / ASG             EC2 / ASG
               AZ-1                   AZ-2
                 │                     │
                 └──────────┬──────────┘
                            │
                            ▼
                    RDS MySQL Multi-AZ
```

### Engineering Highlights

- Engineered a multi-AZ 3-tier AWS architecture using Terraform.
- Designed VPC networking with public and private subnets.
- Deployed an Application Load Balancer for application traffic distribution.
- Deployed private EC2 application infrastructure.
- Configured Amazon RDS MySQL Multi-AZ for database high availability.
- Containerized application workloads using Docker.
- Managed container images using Amazon Elastic Container Registry (ECR).
- Automated Linux configuration and deployment using Ansible.
- Used AWS Systems Manager Session Manager for secure instance access.
- Implemented IAM roles and AWS Secrets Manager for access and credential management.
- Built GitHub Actions CI/CD using AWS OIDC.
- Automated testing, image delivery, deployment, and health validation.

**Key Technologies:** AWS • Terraform • Ansible • Docker • ECR • EC2 • ALB • RDS • IAM • SSM • Secrets Manager • GitHub Actions

---

## ☸️ 3. Kubernetes GitOps & Monitoring Platform

[**View Project →**](https://github.com/mohamedgamal546/complete-devops-platform)

`Kubernetes` `Docker` `GitHub Actions` `GHCR` `Argo CD` `FastAPI` `Prometheus` `Grafana` `Helm` `Calico` `containerd`

A hands-on DevOps platform demonstrating automated CI/CD, container image publishing, GitOps-based Kubernetes deployments, and infrastructure monitoring in a local VMware-hosted Kubernetes environment.

### Architecture

```text
                  GitHub Repository
                         │
                         ▼
                  GitHub Actions
                         │
                 ┌───────┴────────┐
                 ▼                ▼
               Pytest         Docker Build
                 │                │
                 └───────┬────────┘
                         │
                         ▼
                GitHub Container
                   Registry
                      GHCR
                         │
                         ▼
                GitOps Manifest Update
                         │
                         ▼
                     Argo CD
                         │
                    Git Sync
                         │
                         ▼
                Kubernetes Cluster
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
          FastAPI API            Nginx Demo
              │
              ▼
         Prometheus
              │
              ▼
            Grafana
              │
              ▼
       Gmail Email Alerts
```

### Engineering Highlights

- Built a local Kubernetes cluster using kubeadm, containerd, and Calico on VMware Workstation.
- Developed and containerized a FastAPI REST API with health and readiness endpoints.
- Configured automated application testing using Pytest and GitHub Actions.
- Automated Docker image builds and publishing to GitHub Container Registry (GHCR).
- Implemented Git-based manifest updates as part of the CI/CD workflow.
- Integrated Argo CD for GitOps continuous delivery, automated synchronization, pruning, and self-healing.
- Deployed Kubernetes applications with multiple replicas, health probes, and resource requests and limits.
- Configured Prometheus and Grafana for cluster and workload monitoring.
- Created dashboards for Pod status, CPU utilization, and memory utilization.
- Configured CPU and memory alert rules with Gmail SMTP email notifications.
- Deployed a separate Nginx demo application managed through Argo CD.

### Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Kubernetes | v1.37.4 |
| Container Runtime | containerd 2.2.2 |
| CNI | Calico v3.33.1 |
| Helm | v4.3.3 |
| Argo CD | v3.6.6 |
| Metrics Server | 0.9.0 |
| Cluster Topology | Single-node Kubernetes cluster |

**Key Technologies:** Kubernetes • Docker • GitHub Actions • GHCR • Argo CD • Helm • FastAPI • Prometheus • Grafana

**Environment Scope:** Local single-node learning and demonstration environment hosted on VMware Workstation.

---

## 🚗 4. Edge Autonomous Driving System with DevOps Integration

[**View Project →**](https://github.com/mohamedgamal546/Edge-Autonomous-Driving-System-with-DevOps-Integration)

`Raspberry Pi 4` `Python` `OpenCV` `MQTT` `Docker` `Docker Compose` `Ansible` `GitHub Actions` `Prometheus` `Grafana`

An edge computing and autonomous driving project integrating computer vision, IoT communication, containerization, automation, CI/CD, and monitoring.

### Engineering Highlights

- Designed and deployed a Dockerized microservices platform on Raspberry Pi 4.
- Used Docker Compose for service orchestration.
- Implemented MQTT-based inter-service communication.
- Integrated computer vision using OpenCV.
- Built multi-architecture CI/CD workflows using GitHub Actions.
- Automated deployment to Raspberry Pi using Ansible.
- Implemented Prometheus and Grafana monitoring with health checks and custom metrics.
- Configured automated dashboard provisioning.

**Key Technologies:** Edge Computing • Raspberry Pi • Docker • MQTT • OpenCV • Ansible • GitHub Actions • Prometheus • Grafana

---

## 🖥️ 5. VMware vSphere Enterprise Infrastructure

[**View Project →**](https://github.com/mohamedgamal546/VMware-vSphere-Enterprise-Infrastructure)

`VMware vSphere` `ESXi` `vCenter` `HA` `DRS` `vMotion` `Fault Tolerance` `NFS`

Enterprise virtualization infrastructure built using nested virtualization, focusing on high availability, resource management, networking, storage, and centralized administration.

### Engineering Highlights

- Designed and implemented a VMware vSphere environment with vCenter Server and two ESXi hosts.
- Configured High Availability (HA) and Distributed Resource Scheduler (DRS).
- Implemented vMotion for live virtual machine migration.
- Designed dedicated management, VM, and vMotion networks.
- Configured shared NFS storage.
- Validated infrastructure resilience through ESXi host-failure simulation.
- Tested automated VM failover, live migration, and Fault Tolerance (FT).

**Key Technologies:** VMware vSphere • ESXi • vCenter • HA • DRS • vMotion • NFS

---

## 🪟 6. Enterprise Windows Server Infrastructure

[**View Project →**](https://github.com/mohamedgamal546/Enterprise-Windows-Server-Infrastructure)

`Windows Server` `Active Directory` `AD DS` `DNS` `DHCP` `GPO` `RRAS` `File Services`

An enterprise Windows Server environment focused on identity management, network services, centralized administration, security, and file services.

### Engineering Highlights

- Designed a multi-domain Windows Server environment.
- Implemented Active Directory Domain Services (AD DS).
- Configured domain controllers, Organizational Units (OUs), centralized user management, and delegated access control.
- Configured DHCP, Group Policy, and File Services.
- Implemented NTFS and shared-folder permissions with department-based security controls.
- Configured RRAS VPN.
- Validated domain replication, authentication, DHCP, and file access.

**Key Technologies:** Windows Server • Active Directory • DNS • DHCP • GPO • RRAS • File Services

---

## 🔄 7. Java CI/CD Pipeline Project

[**View Project →**](https://github.com/mohamedgamal546/Java-CI-CD-Pipeline-Project-)

`Java` `Maven` `Docker` `Jenkins` `Azure DevOps` `Git`

A CI/CD project demonstrating automated application builds, testing, containerization, and source-control integration.

### Engineering Highlights

- Containerized a Java application using Maven and Docker.
- Configured CI/CD pipelines using Jenkins and Azure DevOps.
- Automated application build and testing workflows.
- Integrated Git-based source control.
- Automated Docker image build processes.

**Key Technologies:** Java • Maven • Docker • Jenkins • Azure DevOps • Git

---

## 🌦️ 8. Modern Containerized Weather Application

[**View Project →**](https://github.com/mohamedgamal546/modern-devops-weather-app)

`Docker` `Docker Compose` `MySQL` `Microservices`

A containerized application demonstrating multi-service deployment and Docker-based infrastructure management.

### Engineering Highlights

- Built and orchestrated UI, Authentication, Weather, and MySQL services using Docker Compose.
- Configured container networking and service discovery.
- Implemented environment-based configuration.
- Configured persistent MySQL storage using Docker Volumes.
- Managed application credentials through environment variables.
- Excluded sensitive `.env` files from Git version control.

**Key Technologies:** Docker • Docker Compose • MySQL • Microservices • Container Networking • Persistent Storage

---

# 🧰 Technical Toolkit

| Category | Technologies |
|---|---|
| **System Administration** | Linux (Admin I & II), Windows Server, Active Directory, VMware vSphere, Apache, Nginx, Storage |
| **Cloud Platforms** | AWS, GCP, Microsoft Azure, Huawei Cloud |
| **Infrastructure as Code** | Terraform |
| **Automation & Configuration Management** | Ansible, Bash, Python |
| **Containers & Orchestration** | Docker, Docker Compose, Kubernetes, Red Hat OpenShift, Helm |
| **CI/CD & GitOps** | Jenkins, GitHub Actions, Tekton, Argo CD, Git, GitHub, YAML |
| **Monitoring & Observability** | Prometheus, Grafana, Zabbix, Metrics Server |
| **Networking** | TCP/IP, Subnetting, Routing & Switching, DNS, DHCP, Network Troubleshooting |
| **Database Administration** | MySQL, SQL, PL/SQL, Backup & Recovery |
| **Programming & Scripting** | Bash, Python, Go |
| **Security** | IAM, RBAC, ServiceAccounts, Secrets Management, Container Security |

---

# 🏆 Certifications

- 🎖️ **Red Hat Certified System Administrator (RHCSA) – EX200**
- ☁️ **AWS Certified Cloud Practitioner (CLF-C02)**
- ☁️ **Huawei HCCDA – Cloud Native**
- ☁️ **Huawei HCCDA – Tech Essentials**

### Networking Training

- **CCNA: Introduction to Networks**
- **CCNA: Switching, Routing & Wireless Essentials**
- **CCNA: Enterprise Networking, Security & Automation**

### Additional Training

- **ITI – Systems Administration Track**
- **NTI – Cloud Service Management and Operations**
- **AWS Academy – Cloud Foundations**
- **AWS Academy – Cloud Architecting**

---

# 🎓 Education

### Information Technology Institute (ITI – MCIT)

**Intensive Code Camps (ICC) – Systems Administration Track**

📅 **December 2025 – August 2026**

---

### National Telecommunication Institute (NTI)

**Digital Egypt Youth (DEY) – Cloud Service Management and Operations**

📅 **October 2025 – December 2025**

---

### Sinai University

**B.Sc. in Electronics and Communications Engineering**  
Faculty of Engineering

📅 **October 2020 – June 2025**

- **Grade:** Very Good
- **Department Rank:** 3rd
- **Graduation Project:** Edge Autonomous Driving System with DevOps Integration
- **Project Grade:** Excellent (A+)

---

# 🏁 Extracurricular Activities

### Electric Vehicle Universities Rally (EVER) – El Alamein 2024

- Contributed as part of a university engineering team in a national electric vehicle competition.
- Participated in the design and development of a locally built electric vehicle.
- Gained practical experience in engineering collaboration, problem-solving, and teamwork.

---

# 🎯 Current Focus

Continuously developing my technical skills and practical experience in:

- Linux System Administration and Infrastructure Management
- AWS and Cloud Infrastructure
- Kubernetes and Red Hat OpenShift
- DevOps and Platform Engineering
- Infrastructure as Code using Terraform
- Configuration Management using Ansible
- CI/CD Automation and GitOps
- DevSecOps and Container Security
- Monitoring and Observability

My goal is to build infrastructure and platforms that are:

**Reliable • Secure • Scalable • Automated • Observable**

---

# 🤝 Let's Connect

I'm interested in opportunities across:

**DevOps Engineering • Cloud Engineering • Linux System Administration • Site Reliability Engineering (SRE) • Platform Engineering • Infrastructure Engineering**

📧 **Email:** [m.nasser5466@gmail.com](mailto:m.nasser5466@gmail.com)

💼 **LinkedIn:** [linkedin.com/in/mohamed-gamal546](https://www.linkedin.com/in/mohamed-gamal546)

💻 **GitHub:** [github.com/mohamedgamal546](https://github.com/mohamedgamal546)

---

### Build. Automate. Operate. Improve.
