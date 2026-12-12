# 🚀 Automated CI/CD Pipeline for Containerized Web Application Deployment

<img width="1536" height="1024" alt="Automated CI_CD Pipeline Architecture" src="https://github.com/user-attachments/assets/4daecf08-8233-4247-b3f6-152c75e5a470" />


## 📌 Project Overview

This project demonstrates the implementation of an automated CI/CD pipeline using Jenkins, GitHub, Docker, and AWS EC2.

The pipeline automatically fetches application code from GitHub, builds a Docker image, deploys the application inside a Docker container, and verifies successful deployment.

Whenever new code changes are pushed to GitHub, Jenkins detects the changes and automatically triggers the deployment pipeline.

## 🎯 Project Objectives

- Automate application deployment using Jenkins.
- Integrate GitHub with Jenkins.
- Build Docker images automatically.
- Deploy containerized applications on AWS EC2.
- Implement continuous integration and continuous deployment.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Git | Version control |
| GitHub | Source code management |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Nginx | Web server |
| HTML | Web application |

## 🏗️ Project Architecture

Developer → Git → GitHub → Jenkins → Docker Build → Docker Container → Nginx Web Application

## 📂 Project Structure

```text
Automated-CICD-Pipeline-Web-Application/
│
├── Dockerfile
├── Jenkinsfile
├── index.html
└── README.md
```

## ⚙️ Implementation Steps

### Step 1: AWS EC2 Setup

- Created an Ubuntu EC2 instance.
- Configured SSH access.
- Configured AWS Security Group inbound rules.
- Opened the required application and Jenkins ports.

### Step 2: Git and GitHub Integration

- Installed and configured Git.
- Created a GitHub repository.
- Initialized the local Git repository.
- Committed and pushed project files to GitHub.

### Step 3: Docker Setup

- Installed Docker on Ubuntu EC2.
- Created a Dockerfile.
- Built a Docker image for the web application.
- Deployed the application inside a Docker container.

### Step 4: Jenkins Installation

- Installed Java.
- Configured the Jenkins repository.
- Installed and started Jenkins.
- Accessed the Jenkins dashboard.
- Installed the required Jenkins plugins.

### Step 5: Jenkins and Docker Integration

- Configured Jenkins user permissions for Docker access.
- Added Jenkins to the Docker group.
- Verified Docker access from Jenkins.

### Step 6: CI/CD Pipeline Configuration

Created a Jenkinsfile containing the following stages:

1. Git Checkout
2. Docker Build
3. Stop Old Container
4. Deploy Application
5. Verify Deployment

### Step 7: Automated Deployment

- Connected Jenkins with the GitHub repository.
- Configured the Jenkins pipeline.
- Configured Poll SCM to detect repository changes.
- Triggered automatic application deployment after code updates.

## 🔄 CI/CD Workflow

1. Developer updates application code.
2. Changes are pushed to GitHub.
3. Jenkins detects changes through Poll SCM.
4. Jenkins fetches the latest source code.
5. Docker image is built.
6. Previous application container is stopped and removed.
7. New Docker container is deployed.
8. Application availability is verified.

## 🌐 Application Access

After successful deployment, access the application using:

```text
http://YOUR_EC2_PUBLIC_IP:8081
```

Jenkins Dashboard:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Replace `YOUR_EC2_PUBLIC_IP` with your EC2 public IP address.

## ✅ Project Results

- Successfully integrated GitHub with Jenkins.
- Successfully configured Docker integration.
- Implemented automated Docker image building.
- Configured automatic application deployment.
- Successfully deployed the web application on AWS EC2.
- Verified successful Jenkins pipeline execution.

## 💡 Challenges Faced

- Resolved GitHub authentication and permission errors.
- Configured Jenkins Docker permissions.
- Troubleshot Jenkins executor availability.
- Resolved Jenkins temporary disk-space monitoring issues.
- Configured AWS Security Group rules for application access.

## 📚 Skills Learned

- Linux server administration.
- Git and GitHub version control.
- Jenkins pipeline configuration.
- CI/CD implementation.
- Docker image building and container management.
- AWS EC2 deployment.
- Troubleshooting and debugging.

## 👩‍💻 Author

**Shrutika Bagal**

GitHub: https://github.com/Shrutika18

---

⭐ If you find this project useful, feel free to explore the repository!
