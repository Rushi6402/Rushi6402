<div align="center">

# Hi, I'm Rushikesh Patil 👋
### Cloud & DevOps Engineer | AWS | Kubernetes | Terraform

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=800&color=00D9FF&center=true&vCenter=true&width=650&lines=Automating+deployments+one+pipeline+at+a+time+%F0%9F%9A%80;Building+secure+and+scalable+AWS+infrastructure+%E2%98%81%EF%B8%8F;Infrastructure+as+Code+%7C+CI%2FCD+%7C+Kubernetes+%7C+Observability)](https://git.io/typing-svg)

📍 Pune, India &nbsp;•&nbsp; 💼 Open to Cloud / DevOps / SRE opportunities

</div>

---

## 👨‍💻 About Me

I'm a Cloud & DevOps Engineer who designs, automates and operates infrastructure on AWS. I focus on making deployments repeatable, environments reproducible and systems observable, so teams can ship faster with fewer surprises.

- 🏗️ Provisioning AWS infrastructure with **Terraform** (VPC, EKS, RDS, IAM)
- 🔄 Building **CI/CD pipelines** with GitHub Actions, Jenkins and GitLab CI
- ☸️ Deploying and managing workloads on **Kubernetes** with Helm and ArgoCD
- 📊 Setting up monitoring and alerting with **Prometheus, Grafana and CloudWatch**
- 🔐 Applying security best practices: least-privilege IAM, secrets management, image scanning

> *If I do it twice, I script it. If it matters, I monitor it.*

### 🌱 Currently
- 🔭 Exploring **Platform Engineering** and Internal Developer Platforms
- 💰 Learning **FinOps** and AWS cost optimization
- 🔁 Practicing **GitOps** with ArgoCD and Flux
- 🎓 Preparing for: *AWS Solutions Architect / CKA* (edit to match your goal)

---

## 🛠️ Tech Stack

<div align="center">

**☁️ Cloud & IaC**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)

**🐳 Containers & Orchestration**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

**🔄 CI/CD & Version Control**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**📊 Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![ELK](https://img.shields.io/badge/ELK_Stack-005571?style=for-the-badge&logo=elasticstack&logoColor=white)

**🐍 Scripting**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## ☁️ AWS Services I Work With

<div align="center">

| Domain | Services |
|--------|----------|
| **Compute** | EC2, ECS, EKS, Lambda, Fargate |
| **Networking** | VPC, Route53, CloudFront, ALB/NLB |
| **Storage** | S3, EBS, EFS |
| **Databases** | RDS, Aurora, DynamoDB |
| **Security** | IAM, KMS, Secrets Manager, WAF, GuardDuty |
| **Monitoring** | CloudWatch, CloudTrail |
| **DevOps** | CloudFormation, CodePipeline, CodeBuild |

</div>

> ✏️ *Edit this table to list only services you're comfortable discussing in an interview.*

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---------|--------------|-------|
| [**Terraform AWS Modules**](https://github.com/YOUR_USERNAME/YOUR_REPO) | Reusable modules for VPC, EKS and RDS with remote state and environment separation | Terraform, AWS |
| [**K8s GitOps Platform**](https://github.com/YOUR_USERNAME/YOUR_REPO) | GitOps deployments using ArgoCD, Helm and Kustomize | Kubernetes, ArgoCD, Helm |
| [**CI/CD Pipeline Templates**](https://github.com/YOUR_USERNAME/YOUR_REPO) | Reusable multi-environment workflows with build, test, scan and deploy stages | GitHub Actions, Docker |
| [**AWS Cost Optimizer**](https://github.com/YOUR_USERNAME/YOUR_REPO) | Lambda-based tagging and idle resource cleanup | Python, Lambda, EventBridge |
| [**Monitoring Stack**](https://github.com/YOUR_USERNAME/YOUR_REPO) | Prometheus and Grafana dashboards with alert rules for K8s clusters | Prometheus, Grafana |

<div align="center">

[![Pin 1](https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=YOUR_REPO_1&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=ffffff)](https://github.com/YOUR_USERNAME/YOUR_REPO_1)
[![Pin 2](https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=YOUR_REPO_2&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=ffffff)](https://github.com/YOUR_USERNAME/YOUR_REPO_2)

</div>

---

## 🏗️ Example: How I Structure Infrastructure

```hcl
module "vpc" {
  source = "./modules/vpc"

  name        = "prod"
  cidr_block  = "10.0.0.0/16"
  azs         = ["ap-south-1a", "ap-south-1b"]
  environment = "production"
}

module "eks" {
  source = "./modules/eks"

  cluster_name = "prod-eks"
  vpc_id       = module.vpc.vpc_id
  subnet_ids   = module.vpc.private_subnet_ids
}
```

---

## 📈 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&bg_color=0D1117&title_color=00D9FF&icon_color=FF9900&text_color=ffffff" width="48%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=ffffff" width="48%" />

</div>

---

## 📝 Learning in Public

- ✍️ Blog: [Dev.to](https://dev.to/YOUR_PROFILE) / [Medium](https://medium.com/@YOUR_PROFILE)
- 📚 Topics: AWS, Terraform, Kubernetes, CI/CD, cost optimization

---

## 🤝 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_PROFILE)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://yourwebsite.com)
[![Dev.to](https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/YOUR_PROFILE)

![Profile Views](https://komarev.com/ghpvc/?username=YOUR_USERNAME&label=Profile%20Views&color=00D9FF&style=flat-square)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%" />

*"Automate the boring stuff. Build the resilient stuff. Monitor everything."* 🚀

</div>
