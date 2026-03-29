# DevSecOps-Netflix-Project
Complete DevSecOps pipeline for Netflix clone using AWS, Docker, Jenkins, Kubernetes
# 🎬 DevSecOps Netflix Clone Deployment

![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?style=for-the-badge&logo=docker)
![Jenkins](https://img.shields.io/badge/Jenkins-CI/CD-red?style=for-the-badge&logo=jenkins)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue?style=for-the-badge&logo=kubernetes)
![SonarQube](https://img.shields.io/badge/SonarQube-Code_Quality-green?style=for-the-badge&logo=sonarqube)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-orange?style=for-the-badge&logo=prometheus)
![Grafana](https://img.shields.io/badge/Grafana-Visualization-yellow?style=for-the-badge&logo=grafana)

## 📋 Project Overview

A complete **DevSecOps pipeline** for deploying a Netflix clone application using industry-standard tools. This project demonstrates the full software delivery lifecycle — from code to production — with security integrated at every stage.

The application is a Netflix clone that fetches real movie and TV show data using the **TMDB API** and is deployed on **AWS EKS** using **ArgoCD** with full **CI/CD automation** through **Jenkins**.

---

## 🏗️ Architecture
```
Developer → GitHub → Jenkins CI/CD Pipeline
                          │
              ┌───────────┼───────────┐
              │           │           │
         SonarQube      OWASP       Trivy
         (Code Quality) (Dependencies) (Security)
              │
         Docker Build & Push → DockerHub
              │
         AWS EKS Cluster ← ArgoCD (GitOps)
              │
         Netflix App Running on Kubernetes
              │
         Prometheus + Grafana (Monitoring)
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **AWS EC2** | Cloud virtual servers to host all services |
| **Ubuntu 24.04 LTS** | Operating system for EC2 instances |
| **Docker** | Containerize the Netflix application |
| **Jenkins** | Automate CI/CD pipeline |
| **SonarQube** | Static code analysis and quality gates |
| **Trivy** | Container and filesystem vulnerability scanning |
| **OWASP Dependency-Check** | Dependency vulnerability scanning |
| **DockerHub** | Store and distribute Docker images |
| **Prometheus** | Collect and store monitoring metrics |
| **Node Exporter** | Expose server hardware metrics |
| **Grafana** | Visualize monitoring data in dashboards |
| **AWS EKS** | Managed Kubernetes cluster |
| **eksctl** | Create and manage EKS clusters |
| **kubectl** | Kubernetes command-line tool |
| **Helm** | Kubernetes package manager |
| **ArgoCD** | GitOps continuous delivery for Kubernetes |
| **TMDB API** | Movie and TV show data |

---

## 📁 Project Phases

### ✅ Phase 1: AWS EC2 Setup
- Launched 2 EC2 instances (Jenkins Server + Monitoring Server)
- Configured Security Groups with necessary ports
- Associated Elastic IP for static access

### ✅ Phase 2: Docker & Application
- Installed Docker on EC2
- Cloned Netflix clone application
- Built Docker image with TMDB API key
- Deployed application as Docker container

### ✅ Phase 3: CI/CD Pipeline with Jenkins
- Installed Jenkins with required plugins
- Configured SonarQube for code analysis
- Installed Trivy for security scanning
- Set up OWASP Dependency-Check
- Created complete Jenkins pipeline with 10 stages

### ✅ Phase 4: Monitoring
- Installed Prometheus on dedicated monitoring server
- Set up Node Exporter for system metrics
- Installed and configured Grafana
- Imported Jenkins and Node Exporter dashboards

### ✅ Phase 6: Kubernetes with EKS & ArgoCD
- Created EKS cluster using eksctl
- Installed ArgoCD on Kubernetes
- Deployed Netflix app via GitOps with ArgoCD
- Configured application accessible on NodePort 30007

---

## 🔐 Security Integration (DevSecOps)

Security was integrated at **every stage** of the pipeline:

| Stage | Tool | What it checks |
|-------|------|----------------|
| Code | SonarQube | Bugs, vulnerabilities, code smells |
| Dependencies | OWASP | Known vulnerable libraries |
| File System | Trivy FS | Security issues in project files |
| Container | Trivy Image | CVEs in Docker image |
| Infrastructure | AWS Security Groups | Network-level firewall |
| Access | Jenkins Credentials | Secure token-based authentication |

---

## 🚀 Jenkins Pipeline Stages
```groovy
pipeline {
    stages {
        stage('Clean Workspace')        // Remove old build files
        stage('Checkout from Git')      // Pull latest code from GitHub
        stage('SonarQube Analysis')     // Scan code quality
        stage('Quality Gate')           // Check quality standards
        stage('Install Dependencies')   // npm install
        stage('OWASP FS Scan')         // Scan dependencies
        stage('TRIVY FS Scan')         // Scan file system
        stage('Docker Build & Push')    // Build and push image
        stage('TRIVY Image Scan')      // Scan Docker image
        stage('Deploy to Container')    // Run the application
    }
}
```

---

## 📸 Screenshots

### EC2 Instances Running
![EC2 Instances](screenshots/ec2-instances.png)

### Jenkins Pipeline - All Stages Successful
![Jenkins Pipeline](screenshots/jenkins-pipeline.png)

### SonarQube Analysis - Quality Gate Passed
![SonarQube](screenshots/sonarqube.png)

### Prometheus Targets - All UP
![Prometheus](screenshots/prometheus-targets.png)

### Grafana Dashboard - Jenkins Monitoring
![Grafana](screenshots/grafana-dashboard.png)

### ArgoCD - Application Deployed on Kubernetes
![ArgoCD](screenshots/argocd.png)

### Netflix App Running on Kubernetes
![Netflix App](screenshots/netflix-app.png)

---

## ⚙️ Prerequisites

Before running this project you need:
- AWS Account with sufficient permissions
- DockerHub Account
- TMDB API Key (from themoviedb.org)
- GitHub Account

---

## 🔧 Key Commands Used

### Docker
```bash
# Build image with TMDB API key
docker build --build-arg TMDB_V3_API_KEY=<your-key> -t netflix .

# Run container
docker run -d --name netflix -p 8081:80 netflix:latest

# Run SonarQube
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
```

### Prometheus & Grafana
```bash
# Start Prometheus
sudo systemctl start prometheus

# Start Node Exporter
sudo systemctl start node_exporter

# Start Grafana
sudo systemctl start grafana-server
```

### Kubernetes & EKS
```bash
# Create EKS cluster
eksctl create cluster --name Netflix --region ap-south-1 --node-type t3.small --nodes 2

# Update kubeconfig
aws eks update-kubeconfig --name Netflix --region ap-south-1

# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.4.7/manifests/install.yaml

# Get ArgoCD password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---

## 📊 Monitoring Dashboards

| Dashboard | Grafana ID | Purpose |
|-----------|-----------|---------|
| Jenkins Performance | 9964 | Monitor CI/CD pipeline metrics |
| Node Exporter Full | 1860 | Monitor server hardware metrics |

---

## 🌐 Access Points

| Service | Port | URL |
|---------|------|-----|
| Netflix App (Docker) | 8081 | http://EC2-IP:8081 |
| Jenkins | 8080 | http://EC2-IP:8080 |
| SonarQube | 9000 | http://EC2-IP:9000 |
| Prometheus | 9090 | http://Monitoring-IP:9090 |
| Grafana | 3000 | http://Monitoring-IP:3000 |
| Netflix App (K8s) | 30007 | http://Node-IP:30007 |
| ArgoCD | 443 | https://ArgoCD-LB-URL |

---

## 👨‍💻 Author

**Aqib Mehmood Qureshi**
- GitHub: [@aqibqureshi](https://github.com/aqibqureshi)
- LinkedIn: [Add your LinkedIn URL here]

---

## 📚 References

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Docker Documentation](https://docs.docker.com/)
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [SonarQube Documentation](https://docs.sonarqube.org/)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)

---

⭐ **If you found this project helpful, please give it a star!**
