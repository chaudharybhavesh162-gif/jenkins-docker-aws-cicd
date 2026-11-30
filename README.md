# 🚀 Jenkins + Docker + AWS EC2 CI/CD Portfolio Project

<p align="center">
  <img src="https://img.shields.io/badge/DevOps-CI%2FCD-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jenkins-Pipeline-red?style=for-the-badge&logo=jenkins" />
  <img src="https://img.shields.io/badge/Docker-Containerization-blue?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazonaws" />
</p>

## 🌟 Overview
A portfolio example showing how a simple static website can be packaged into a Docker image and delivered through a Jenkins pipeline. The intended workflow uses GitHub for source control, Docker Hub as the image registry, and an AWS EC2 Linux host as the deployment target.

> **Portfolio status:** Starter template / not yet executed end-to-end. Update this status and add evidence only after you have tested the pipeline yourself.

## 🧰 Tools
- Git and GitHub — source control
- Jenkins — pipeline automation
- Docker — container image
- Docker Hub — image registry
- AWS EC2 — deployment host

## 🏗️ Intended workflow

```text
Developer → GitHub → Jenkins → Docker build → Docker Hub → AWS EC2
```

## 📁 Repository structure

```text
.
├── app/
│   └── index.html
├── screenshots/
│   └── README.md
├── .gitignore
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## ⚙️ Pipeline stages
1. Checkout source from the configured Git repository.
2. Build a Docker image.
3. Authenticate to Docker Hub using a Jenkins credential.
4. Push the image to Docker Hub.
5. (Optional) Deploy the image to an EC2 host over SSH.

## 🔐 Jenkins credentials to configure
Create these credentials in Jenkins before enabling the relevant stages:
- `dockerhub-creds` — Username/password credential for Docker Hub.
- `ec2-ssh-key` — SSH private key credential for the deployment host.

Do not put passwords, access keys, private keys, `.pem` files, or tokens in this repository.

## 🧪 Before using the pipeline
1. Replace `DOCKERHUB_USERNAME` in `Jenkinsfile` with your Docker Hub username.
2. Configure the Jenkins credentials listed above.
3. Configure the Git repository URL in the Jenkins job, or update the checkout stage.
4. If using the deployment stage, replace `EC2_HOST` with your EC2 public DNS/IP and confirm SSH access.
5. Review the commands and test in a disposable environment before using them.

## 📸 Evidence
Add your own screenshots to `screenshots/` after testing:
- Jenkins successful build
- Docker Hub image tag
- Running application in the browser

## 📌 Learning objectives
- Understand the structure of a declarative Jenkins pipeline.
- Build and tag a Docker image.
- Store registry credentials securely in Jenkins.
- Understand the steps involved in deploying a container to EC2.

## 👨‍💻 Author
**Bhavesh Tiwari**  
Aspiring DevOps & Multi-Cloud Engineer

---
⭐ This repository is a learning/portfolio template. It does not claim a verified production deployment.
