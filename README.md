# Hi, I'm Ajay Gupta

**Linux & DevOps Engineer** · Noida, India · Open to work (immediate joiner)

I build and run Linux infrastructure and cloud/DevOps pipelines. At Swift Labs Tech I managed production servers for a CPaaS/SMS platform: Nginx load balancing, a Zero Trust firewall, MySQL tuning, Bash automation, server migrations and Prometheus + Grafana monitoring. Alongside, I build end-to-end projects on AWS, Kubernetes and DevSecOps pipelines.

**Open to:** Linux Administrator · DevOps Engineer · Cloud Support · Junior SRE
**Locations:** Noida · Gurugram · Pune · Mumbai · Bengaluru · Hyderabad · Remote

---

## What I Work With

**Linux & Security**
`Ubuntu` `Nginx (LB, SSL, Reverse Proxy)` `nftables` `iptables` `Fail2Ban` `SSH Hardening` `sysctl tuning` `PAM limits` `tcpdump` `tshark` `Trivy` `Bandit`

**Cloud & IaC**
`AWS (EC2, S3, CloudFront, IAM, EBS, Lambda)` `Azure (Static Web Apps, VNet)` `Terraform`

**DevOps & CI/CD**
`Docker` `Docker Compose` `Kubernetes (Minikube)` `Jenkins` `GitHub Actions` `Docker Hub` `SBOM (CycloneDX)`

**Monitoring & Database**
`Prometheus` `Grafana` `Node Exporter` `MySQL (DBA, tuning, access control)`

**Scripting**
`Bash` `Python` `Cron` `flock` `logrotate`

---

## Production Work (Swift Labs, 2026)

Things I built and ran in production:

- **Nginx load balancer**: round-robin across 6 DLR service replicas, SSL/TLS termination, IP whitelisting; 20-router upstream (least_conn) for SMS routing
- **Zero Trust firewall**: nftables config-file-based and reboot-persistent; iptables rate limiting with custom chains
- **Bash automation suite**: vendor sync (API to MySQL), PID-locked service management for 20+ instances, 5-minute IP sync cron
- **OS performance tuning**: sysctl TCP buffers, PAM nofile/nproc, MySQL max_connections 151 to 5000
- **Multi-server migration**: moved services from a central server to dedicated core servers; provisioned new servers from scratch with zero data loss
- **SSH hardening**: dual-port setup (22/2232) across 3 production servers, key-based auth, brute-force rate limiting
- **Dynamic firewall webhook**: SMPP_CLIENTS iptables chain with automated IP sync (port 9000)
- **Disaster recovery**: restored a live Ubuntu 24.04 server after an /etc directory wipe with zero downtime
- **Prometheus + Grafana**: metric collection and external API endpoint health monitoring

---

## Projects

### InfraPulse: Containerized 3-Tier Monitor with Automated DevSecOps
> Docker · Terraform · AWS EC2 · Jenkins · GitHub Actions · Trivy · Bandit · Nginx · FastAPI · MySQL

- 3-tier app (FastAPI, MySQL 8.0, Nginx) with non-root containers, healthchecks, persistent volumes and a Prometheus `/metrics` endpoint
- AWS EC2 provisioned and hardened with Terraform: IMDSv2 enforced, encrypted EBS, admin-only SSH CIDR
- Dual CI/CD: Declarative Jenkinsfile (GitHub webhook, rollback tags) and GitHub Actions, deploying over SSH behind Nginx with Let's Encrypt SSL
- 5-gate DevSecOps pipeline: Trivy (filesystem, IaC, secrets, image gate on HIGH/CRITICAL), Bandit SAST and CycloneDX SBOM; remediated dependency, Dockerfile and Terraform findings down to 0 fixable HIGH/CRITICAL CVEs

---

### LinkPulse: Kubernetes Deployment
> Kubernetes · Minikube · Docker · FastAPI

FastAPI service and web app on Kubernetes: namespaces, ReplicaSets, rolling updates with rollbacks and CoreDNS service discovery; debugged ImagePullBackOff and pod failures hands-on. Next: ConfigMaps, Secrets and persistent volumes.

---

### 3-Tier App on AWS: Terraform + Docker + Prometheus
> AWS EC2 · Terraform · Docker Compose · Prometheus · Grafana · Node Exporter · GitHub Actions

Provisioned EC2 via Terraform, deployed a 6-container stack with Docker Compose, and built full Prometheus + Grafana observability (Dashboards as Code). Debugged 5 real production failures end-to-end: OOM crash, volume mount, DB schema injection, DNS misconfiguration, HTTPS bypass.

---

### AWS S3 + CloudFront: Secure Static Hosting
> S3 · CloudFront · OAC · IAM · GitHub Actions · HTTPS

Private S3 + CloudFront CDN with Origin Access Control and HTTPS enforced. GitHub Actions deploys and invalidates the cache on every push, with zero manual steps.

---

### AI Log Analyzer
> Python · AWS Lambda · Gemini API · Twilio

Serverless log analysis: reads Linux syslog, sends ERROR patterns to the Gemini API for root cause and remediation, and delivers a WhatsApp alert via Twilio.

---

### Earlier project: Pdfora (retired)
> Azure Static Web Apps · Docker · GitHub Actions · React · TypeScript · Nginx

PDF tools platform with a 21MB multi-stage Docker image and git push to Docker Hub to Azure deploy in under 2 minutes. The live site has since been retired.

---

## Certifications

- Python: HackerRank
- AZ-900 Azure Fundamentals *(in progress)*
- AWS Solutions Architect Associate *(pursuing)*

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ajgupta01-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/ajaygupta-devops/)
[![GitHub](https://img.shields.io/badge/GitHub-ajay--049-black?style=flat&logo=github)](https://github.com/ajay-049)
[![Email](https://img.shields.io/badge/Email-Ajaygupta805288%40gmail.com-red?style=flat&logo=gmail)](mailto:Ajaygupta805288@gmail.com)
