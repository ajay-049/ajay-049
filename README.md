# Hi, I'm Ajay Gupta

**Linux Infrastructure & DevOps Engineer** · Noida, India

I manage production Linux infrastructure at a CPaaS/SMS platform company — Nginx load balancing, Zero Trust firewall, MySQL DBA, Bash automation, server migrations, and Prometheus+Grafana observability. On the side, I build and ship cloud projects on AWS and Azure.

---

## What I Work With

**Linux & Security**
`Ubuntu` `Nginx (LB, SSL, Reverse Proxy)` `nftables` `iptables` `Fail2Ban` `SSH Hardening` `sysctl tuning` `PAM limits` `tcpdump` `tshark`

**Cloud & IaC**
`AWS (EC2, S3, CloudFront, IAM, EBS, Lambda)` `Azure (Static Web Apps)` `Terraform`

**DevOps & CI/CD**
`Docker` `Docker Compose` `GitHub Actions` `Multi-Stage Builds` `Docker Hub`

**Monitoring & Database**
`Prometheus` `Grafana` `Node Exporter` `MySQL (DBA, tuning, access control)`

**Scripting**
`Bash` `Python` `Cron` `flock` `logrotate`

---

## Production Work (Swift Labs)

Things I've actually built and run in production:

- **Nginx load balancer** — round-robin across 6 DLR service replicas, SSL/TLS termination, IP whitelisting
- **Zero Trust firewall** — nftables config-file-based, reboot-persistent; iptables rate limiting with custom chains
- **Bash automation suite** — vendor sync (API→MySQL), PID-locked service management for 30+ instances, 5-min IP sync cron
- **OS performance tuning** — sysctl TCP buffers, PAM nofile/nproc, MySQL max_connections 151→5000
- **Full server migration** — DB backup, transfer, new server provisioning with zero data loss
- **SSH hardening** — dual-port migration (22/2232) across 3 production servers, key-based auth, brute-force rate limiting
- **Dynamic firewall webhook** — SMPP_CLIENTS iptables chain with automated IP sync (port 9000)
- **Prometheus + Grafana** — metric collection, external API endpoint health monitoring

---

## Projects

### [Pdfora](https://pdfora.com) — Live SaaS Product
> Azure Static Web Apps · Docker · GitHub Actions · React · TypeScript · Nginx

PDF tools platform — multi-stage Docker build (21MB image). Full CI/CD: git push → Docker Hub → Azure deploy in under 2 minutes. Live at pdfora.com.

---

### 3-Tier App on AWS — Terraform + Docker + Prometheus
> AWS EC2 · Terraform · Docker Compose · Prometheus · Grafana · Node Exporter · GitHub Actions

Provisioned EC2 via Terraform IaC, deployed 6-container stack with Docker Compose, full Prometheus + Grafana observability (Dashboards as Code). Debugged 5 real production failures end-to-end: OOM crash, volume mount, DB schema injection, DNS misconfiguration, HTTPS bypass.

---

### AWS S3 + CloudFront — Secure Static Hosting
> S3 · CloudFront · OAC · IAM · GitHub Actions · HTTPS

Private S3 + CloudFront CDN with Origin Access Control. HTTPS enforced. GitHub Actions auto-deploys and cache-invalidates on every push. Zero manual steps.

---

### AI Log Analyzer
> Python · Gemini API · Linux

AI-powered Linux log analysis tool — identifies root cause and suggests remediation from server logs. Targeting AWS Lambda deployment.

---

## Certifications

- Python — HackerRank
- AZ-900 Azure Fundamentals *(in progress)*
- AWS Solutions Architect Associate *(pursuing)*

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ajgupta01-blue?style=flat&logo=linkedin)](https://linkedin.com/in/ajgupta01)
[![GitHub](https://img.shields.io/badge/GitHub-ajay--049-black?style=flat&logo=github)](https://github.com/ajay-049)
[![Pdfora](https://img.shields.io/badge/Live_Product-pdfora.com-green?style=flat)](https://pdfora.com)
