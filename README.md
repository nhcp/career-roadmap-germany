# 🚀 Career Roadmap — Hybrid Infrastructure & DevOps Engineer
### Germany 2026 | EE Degree + 6 Months Full-Time Study

This is my personal career roadmap targeting Junior DevOps, Cloud, and Infrastructure Engineering roles in Germany. Built for the German job market — international startups, local startups, and Mittelstand companies.

---

## 👤 My Background

- Electrical & Electronic Engineering degree
- Currently learning: Linux, Bash scripting, Docker
- Location: Germany (open to relocate anywhere in Germany)
- Study: 8 hours/day full-time
- Target: First junior role in 6 months

---

## 🎯 Target Companies

### 1. International Startups in Germany
Companies with strong international teams operating in Germany. Work almost entirely in English.

- **Examples:** N26, Zalando, Auto1, Delivery Hero, SumUp, Personio, GetYourGuide
- **Stack:** Docker, Kubernetes, AWS, Terraform, GitHub Actions, Prometheus
- **German needed:** None — interviews and daily work in English
- **My advantage:** Portfolio projects + certifications speak louder than degree

### 2. Local German Startups
German-founded startups, growing fast, often use Hetzner infrastructure.

- **Examples:** German SaaS companies, fintech, healthtech, proptech startups
- **Stack:** Hetzner + Docker + K8s + GitLab CI + Terraform + Ansible
- **German needed:** Basic — many technical teams work in English
- **My advantage:** Hetzner knowledge is directly relevant — most use it

### 3. Mittelstand Companies
German medium-sized companies (50-500 employees). Classic hybrid: on-premise servers + cloud. This is where the hybrid role lives.

- **Examples:** Manufacturing, logistics, regional banks, engineering firms
- **Stack:** VMware + Windows Server + Azure + Ansible + PowerShell + Docker
- **German needed:** B1 minimum
- **My advantage:** Hybrid skills (Linux + Windows + cloud) are rare at junior level

---

## 💼 Job Titles I Am Targeting

| Job Title | Target Company |
|---|---|
| Junior DevOps Engineer | International + Local Startups |
| Junior Cloud Engineer | International + Local Startups |
| Junior Infrastructure Engineer | Local Startups + Mittelstand |
| Junior IT Operations Engineer | Mittelstand |
| Junior Platform Engineer | International Startups |
| Junior Systems Engineer | Mittelstand + Local Startups |

---

## 🗺️ 6-Month Study Roadmap

### Phase 1 — Foundation (Month 1)
**Linux + Bash + Networking + Cloudflare**

| Topic | What I Learn | Practice |
|---|---|---|
| Linux | Navigation, permissions, users, SSH, systemd, logs | Hetzner CX11 VPS (€4/month) |
| Bash | Variables, loops, functions, error handling, cron | bash-masterclass repo (modules 01-06) |
| Networking | TCP/IP, DNS, ports, firewalls, VLANs | Configure UFW + Hetzner Firewall |
| Cloudflare | WAF, Tunnel, Access, DNS | Domain + Cloudflare in front of Hetzner |

**How Cloudflare connects to everything:**
```
User → Cloudflare WAF → Hetzner Firewall (Cloudflare IPs only) → Nginx → Docker containers
```
Server IP is completely hidden. Zero open inbound ports. This is GDPR-compliant architecture.

---

### Phase 2 — Windows + VMware (Month 1-2)
**Windows Server + VMware ESXi + PowerShell — Mittelstand Track**

| Topic | What I Learn | Practice |
|---|---|---|
| VMware ESXi | Create and manage VMs, vCenter, snapshots, vMotion | VMware Workstation Pro (free for personal use) |
| Windows Server | Active Directory, DNS, DHCP, file shares, RDP | Windows Server 2025 evaluation (free 180 days) |
| PowerShell | Variables, loops, functions, AD management, Azure | WSL2 + Azure Cloud Shell |
| Ansible for Windows | WinRM connection, win_feature, win_user modules | Ansible playbook managing Windows Server VM |

**How VMware connects to the rest:**
```
Physical Server
  → VMware ESXi (hypervisor)
    → Linux VMs → Docker containers → your apps
    → Windows Server VMs → Active Directory + file shares
  → Ansible manages ALL VMs (Linux via SSH, Windows via WinRM)
  → Terraform can provision VMs via VMware provider
```

---

### Phase 3 — Containers + CI/CD (Month 2)
**Docker + Git + GitHub Actions + GitLab CI + Azure DevOps**

| Topic | What I Learn | Practice |
|---|---|---|
| Docker | Dockerfile, Compose, layers, security, Trivy scanning | Containerize a Flask app on Hetzner |
| Git | Branching, PRs, conflict resolution, GitFlow | bash-masterclass repo workflow |
| GitHub Actions | Pipelines, secrets, matrix builds, deploy to Hetzner | Full test → scan → push → deploy pipeline |
| GitLab CI | Self-hosted GitLab, runners, .gitlab-ci.yml | Install GitLab on Hetzner VPS |
| Azure DevOps | Pipelines, repos, integration with Azure | Microsoft Learn free labs |

**How Docker connects to everything:**
```
Developer pushes code
  → GitHub Actions triggers
    → docker build → trivy scan → docker push to GHCR
      → SSH to Hetzner → docker compose up
        → Nginx routes traffic → Prometheus scrapes metrics
```

**Portfolio Project 1:** Flask app + Nginx + PostgreSQL on Docker Compose. GitHub Actions deploys automatically to Hetzner. Cloudflare in front. Trivy scan passes.

---

### Phase 4 — Automation + IaC (Month 3)
**Terraform + Ansible + Secrets + Python**

| Topic | What I Learn | Practice |
|---|---|---|
| Terraform | Providers, state, modules, workspaces | Provision Hetzner + AWS + Azure with same codebase |
| Ansible | Playbooks, roles, idempotency, Vault | Configure Linux AND Windows servers |
| Secrets | sops + age, HashiCorp Vault, Azure Key Vault | Encrypt secrets in Git safely |
| Python | Scripting, Hetzner API, boto3, testinfra | Infrastructure automation scripts |

**The Terraform + Ansible handoff:**
```
terraform apply → creates server → outputs IP
  → ansible-playbook reads IP → configures server
    → GitHub Actions runs both automatically
      → One git push = complete environment rebuilt
```

**Multi-cloud Terraform — same tool, different provider:**
```hcl
# Hetzner (startups)
resource "hcloud_server" "app" {
  location    = "nbg1"        # Nuremberg
  server_type = "cx21"
}

# AWS (international startups)
resource "aws_instance" "app" {
  ami    = "ami-0faab6bdbac9486fb"   # Ubuntu Frankfurt
  region = "eu-central-1"            # ALWAYS Frankfurt for Germany
}

# Azure (Mittelstand)
resource "azurerm_linux_virtual_machine" "app" {
  location = "Germany West Central"  # ALWAYS this for Germany
}
```

> ⚠️ **GDPR Rule:** Always use `eu-central-1` for AWS and `Germany West Central` for Azure. Mention this in every interview without being asked.

**Portfolio Project 2:** Terraform provisions Hetzner server. Ansible configures it. Secrets encrypted with sops. GitHub Actions runs the full pipeline. Destroy and rebuild in one command.

---

### Phase 5 — Kubernetes + Monitoring (Month 4)
**K8s + Helm + Prometheus + Grafana + Loki + OpenTelemetry**

| Topic | What I Learn | Practice |
|---|---|---|
| Kubernetes | Deployments, Services, Ingress, RBAC, health probes | K3s on 3x Hetzner CX11 nodes |
| Helm | Install charts, customize values, upgrade, rollback | Install monitoring stack with one command |
| Prometheus | Metrics, PromQL, exporters, Alertmanager | Monitor K3s cluster and apps |
| Grafana | Dashboards, data sources, alerting | Custom dashboards for all three pillars |
| Loki | Log aggregation, LogQL, Promtail | Centralized logs from all containers |
| OpenTelemetry + Tempo | Distributed tracing | Find slow requests across microservices |

**The three observability pillars:**
```
METRICS (Prometheus + Grafana)
  → Numbers over time: CPU, RAM, request rate, error rate
  → Alert when threshold crossed

LOGS (Loki + Promtail + Grafana)
  → Text output from all applications
  → Search: "show all ERROR lines from last 1 hour"

TRACES (OpenTelemetry + Grafana Tempo)
  → Track one request through multiple services
  → Find: "which function call took 3 seconds?"
```

**Hetzner K8s options:**
| Option | Cost | Best For |
|---|---|---|
| K3s self-managed (3x CX11) | ~€12/mo | Learning + small startups |
| Hetzner Managed K8s (HKS) | Worker nodes only | Standard German startup choice |
| AWS EKS | ~$72/mo + workers | International startups |
| Azure AKS | Free control plane + workers | Mittelstand Microsoft stack |

**Portfolio Project 3:** K3s on Hetzner. App with Deployment, Service, Ingress, resource limits. Helm installs monitoring stack. Grafana shows all 3 observability pillars. Alert fires on error rate.

---

### Phase 6 — Cloud Platforms (Month 5)
**AWS + Azure + Azure AD**

**AWS vs Hetzner — what changes:**
| Concept | Hetzner | AWS |
|---|---|---|
| Server | CX11/CX21 VPS | EC2 t3.micro |
| Private Network | Private Network vSwitch | VPC + Subnets + Routes |
| Object Storage | Hetzner Object Storage | S3 (same API — skills transfer!) |
| Identity | SSH keys | IAM users, roles, policies |
| Managed K8s | Hetzner HKS | EKS (~$72/mo control plane) |

**Critical Azure services for Mittelstand:**
| Service | Why It Matters |
|---|---|
| Azure AD / Entra ID | Every Mittelstand company runs this — manage daily |
| Azure Arc | Manage on-prem servers from Azure portal — hybrid management |
| AKS | Managed Kubernetes — same kubectl skills |
| Azure DevOps | Microsoft shops use instead of GitHub |
| Azure Key Vault | Secrets management for Azure workloads |

---

### Phase 7 — AI Ops (Month 5-6)
**Ollama + Open WebUI + Qdrant + Langfuse — GDPR AI Stack**

German companies want AI but cannot send data to OpenAI due to GDPR. Solution: self-hosted LLMs.

**The complete self-hosted AI stack:**
```yaml
services:
  ollama:          # Runs LLM locally — Mistral, Llama 3, Phi-3
    image: ollama/ollama:latest

  open-webui:      # Self-hosted ChatGPT interface for users
    image: ghcr.io/open-webui/open-webui:main

  qdrant:          # Vector database for company documents (RAG)
    image: qdrant/qdrant:latest

  langfuse:        # Tracks AI quality, latency, cost — LLM observability
    image: langfuse/langfuse:latest
```

**How everything connects:**
```
Terraform → provisions CPX31 Hetzner (~€15/month)
Ansible   → installs Docker, configures server
Compose   → starts Ollama + Open WebUI + Qdrant + Langfuse
Cloudflare Tunnel → Open WebUI accessible, ZERO open server ports
Prometheus → scrapes Ollama metrics
Grafana    → AI performance dashboard
```

**GDPR benefit:** Zero data leaves Germany. Company pays nothing to OpenAI. All conversations stay on Hetzner server.

> 💡 **Interview script:** "I deployed a GDPR-compliant self-hosted AI stack on Hetzner. Ollama runs Llama 3, exposed via Cloudflare Tunnel with zero open server ports, monitored with Prometheus and Langfuse, provisioned with Terraform and Ansible." That sentence covers infrastructure + security + AI + monitoring + IaC. No other junior candidate will say this.

**Portfolio Project 4:** Terraform + Ansible + Docker Compose deploys entire AI stack. Cloudflare Tunnel. Prometheus + Grafana monitoring. README explains GDPR rationale.

---

## 🗓️ Timeline Overview

| Month | Primary Focus | Milestone | Certification |
|---|---|---|---|
| 1 | Linux + Bash 01-06 + Networking + Cloudflare + Windows basics | Confident on Linux and Windows. Cloudflare protecting Hetzner. | — |
| 2 | Docker + Git + GitHub Actions + GitLab CI + Bash 07-11 | Live app on Hetzner with CI/CD pipeline. Project 1 done. | — |
| 3 | Terraform + Ansible + Secrets + Python | Full IaC: rebuild environment in one command. Project 2 done. | Terraform Associate |
| 4 | Kubernetes + Helm + Monitoring + Bash 12-15 on Hetzner | K8s with full observability. CKAD practice starts. Project 3 done. | — |
| 5 | AWS CCP + AZ-900 + VMware medium + Ollama AI stack | Two certs passed. AI stack deployed. Project 4 done. | AWS CCP + AZ-900 |
| 6 | CKAD prep + Portfolio polish + CV + Apply | First interviews. CKAD exam. First offer. | CKAD |

---

## 📁 Portfolio Projects

| # | Project | Technologies | What It Proves |
|---|---|---|---|
| 1 | Containerized App + CI/CD | Docker, Nginx, PostgreSQL, GitHub Actions, Hetzner, Cloudflare | Can containerize and auto-deploy |
| 2 | Full IaC Environment | Terraform, Ansible, sops, GitHub Actions | Infrastructure as code, zero manual steps |
| 3 | Kubernetes + Observability | K3s, Helm, Prometheus, Grafana, Loki, Tempo | Production K8s with full monitoring |
| 4 | GDPR AI Stack | Ollama, Open WebUI, Qdrant, Langfuse, Terraform | AI infrastructure + GDPR knowledge |

---

## 🏆 Certifications

| Certification | Provider | Month | Cost | Value in Germany |
|---|---|---|---|---|
| Terraform Associate | HashiCorp | Month 3 | ~€70 | Medium-high |
| AWS Cloud Practitioner | AWS | Month 5 | ~€100 | High — expected baseline |
| AZ-900 Azure Fundamentals | Microsoft | Month 5 | ~€80 | High — Azure dominates Mittelstand |
| CKAD | CNCF | Month 6 | ~€395 | Very high — K8s everywhere |

> Total budget: ~€650. Start saving now.

---

## ✅ Skills Map Per Target

| Skill | International Startup | Local Startup | Mittelstand |
|---|---|---|---|
| Linux | Deep | Deep | Deep |
| Bash | Deep | Deep | Medium |
| Docker + Compose | Deep | Deep | Medium |
| Kubernetes | Deep | Medium | Basic |
| Terraform | Deep | Deep | Medium |
| Ansible | Medium | Deep | Deep |
| GitHub Actions | Deep | Medium | Basic |
| GitLab CI | Basic | Deep | Medium |
| AWS | Medium | Basic | Basic |
| Azure | Basic | Basic | Medium |
| Prometheus + Grafana | Deep | Medium | Medium |
| Cloudflare | Medium | Medium | Basic |
| Python | Medium | Medium | Basic |
| Windows Server | No | Basic | Medium |
| PowerShell | No | Basic | Medium |
| VMware ESXi | No | Basic | Medium |
| Ollama AI Stack | Differentiator | Differentiator | Bonus |

---

## 📋 Before You Apply

### GitHub Profile Checklist
- [ ] Profile README.md created and filled
- [ ] All 4 portfolio projects pinned
- [ ] Every project has clear README with architecture decisions
- [ ] Daily contributions visible — no long gaps
- [ ] Commit messages are clear: `feat: add nginx config` not `update stuff`

### What You Need Before First Application
- [ ] AWS CCP certification passed
- [ ] AZ-900 certification passed
- [ ] CKAD passed or in progress
- [ ] All 4 portfolio projects on GitHub
- [ ] LinkedIn profile complete with GitHub link
- [ ] German CV with professional photo (Lichtbild)

### German CV Notes
- **Lichtbild (photo):** required — professional headshot, business attire
- **Length:** 1-2 pages maximum
- **Certifications:** list prominently near the top
- **GitHub link:** include — more important than a portfolio website
- **Language:** honest skill levels only — German companies respect honesty

---

## 🔍 Where to Apply

| Platform | URL | Best For |
|---|---|---|
| LinkedIn | linkedin.com | International startups + all sizes |
| StepStone | stepstone.de | All company sizes in Germany |
| Xing | xing.com | Mittelstand specifically |
| startup.jobs | startup.jobs | Startups only |
| arbeitnow | arbeitnow.com | English-speaking roles |
| IT-Jobs.de | it-jobs.de | IT-specific Germany |
| Glassdoor | glassdoor.de | Research salaries before applying |
| Indeed | indeed.de | All company sizes |

### IT Consultancies — Best First Employer
IT consultancies hire juniors, train them, and send them to work at client companies. Fast learning, varied experience, work mostly in English.

| Company | Notes |
|---|---|
| codecentric | Very respected, strong DevOps culture |
| INNOQ | High technical standards |
| Thoughtworks Germany | International, strong engineering |
| Capgemini Germany | Many junior openings, structured training |
| msg systems | Strong in banking and insurance clients |
| Mayflower | Munich-based, strong tech culture |
| Accenture Germany | Many openings, varied projects |

### Salary Ranges — Germany 2026
| Role | Company Type | Salary Range |
|---|---|---|
| Junior DevOps Engineer | International startup | €40,000 – €54,000 |
| Junior Cloud Engineer | Any | €40,000 – €52,000 |
| Junior IT Operations Engineer | Mittelstand | €42,000 – €56,000 |
| Junior Platform Engineer | Scale-up | €45,000 – €58,000 |
| Junior at IT consultancy | Consultancy | €40,000 – €52,000 |

> 💡 **Blue Card:** IT roles in Germany qualify for the EU Blue Card (minimum ~€45,934/year gross in 2026). Leads to permanent residency. Ask about it in every interview.

---

## 💬 Interview Preparation

| Topic | Question | Answer |
|---|---|---|
| Architecture | Walk me through deploying a new web app | Cloudflare WAF → Hetzner Firewall → Nginx → Docker → DB on private network |
| K8s debugging | Pod is CrashLoopBackOff — what do you do? | kubectl describe → logs --previous → exec into container → fix |
| Terraform | Two people run terraform apply at same time? | State locking with S3 + DynamoDB backend prevents conflicts |
| Secrets | How do you manage secrets in CI/CD? | sops + age or Key Vault — never plain environment variables in YAML |
| Networking | App cannot connect to database — debug? | ss -tlnp, docker network inspect, check UFW rules, test with curl |
| Hetzner vs AWS | Why Hetzner for a German startup? | 3x cheaper, EU-based, no Schrems II concerns, simpler setup |
| Windows + Linux | Can you manage both? | Ansible for Linux via SSH, Ansible WinRM + PowerShell for Windows |
| VMware | VM not starting in vCenter — first steps? | Check datastore space, resource pools, review ESXi logs |
| AI Ops | Deploy AI tool for internal use? | Ollama on Hetzner, Open WebUI, Cloudflare Tunnel, Langfuse monitoring |
| GDPR | Why self-hosted LLM? | Zero data leaves Germany, no OpenAI dependency, full GDPR compliance |

---

## 📚 Key Resources

| Resource | URL | Use For |
|---|---|---|
| bash-masterclass | github.com/nhcp/bash-masterclass | My Bash scripting course repo |
| TechWorld with Nana | YouTube | Docker, K8s, Ansible, Terraform, Prometheus |
| linuxcommand.org | linuxcommand.org | Linux fundamentals |
| killercoda.com | killercoda.com | K8s browser labs — CKAD daily practice |
| shellcheck | shellcheck.net | Every Bash script I write |
| Terraform tutorials | developer.hashicorp.com/terraform/tutorials | Official Terraform tutorials |
| Adrian Cantrill AWS | learn.cantrill.io | Best AWS course |
| Microsoft Learn | learn.microsoft.com | Azure + Windows Server + PowerShell |
| Grafana Labs tutorials | grafana.com/tutorials | Loki, Tempo, dashboards |
| Hetzner Community | community.hetzner.com | Hetzner-specific guides |

---

*EE Degree + 6 Months Full-Time Study + Real Projects = Junior Job in Germany*
*An average student who builds 4 real projects and has 2 certifications will beat a strong student who only studied theory.*