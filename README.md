# 🐳 Docker Setup & Configuration in Linux (For OpenVAS)

> **Summary:** Documented the process of installing and configuring Docker to run OpenVAS in a containerized environment. This included installing Docker, enabling the service, pulling the correct OpenVAS image, and running it with port mappings. This project demonstrates persistence in troubleshooting installation issues and configuring services in Docker.

---

## 🎯 Objective
Install Docker, configure it properly, and deploy the OpenVAS vulnerability scanner using a containerized setup.

---

## 🛠️ Environment
- OS: Kali Linux (lab environment)  
- Tool: **Docker Engine (docker.io)**  
- Target Service: **OpenVAS (via Docker image)**  

---

## 🚀 Workflow

### 1) Install Docker
- Updated package list and installed Docker:
  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt install docker.io -y
### 2) Enable & Start Docker
- Enabled Docker to run at startup and started the service:
  ```bash
  sudo systemctl enable docker
  sudo systemctl start docker
### 3) Verify Installation
- Checked Docker version and status:
  ```bash
  docker --version
  sudo systemctl status docker
### 4) Find Correct OpenVAS Docker Image
- Researched and identified a Docker image for OpenVAS/Greenbone Security Assistant that was compatible with Kali Linux version ARM64.
- Pulled the image:
  ```bash
  docker pull immauss/openvas
### 5) Run OpenVAS Container
- Ran the container with appropriate port mapping:
  ```bash
  docker run -d -p 8080:9392 immauss/openvas
- Ensured container was running:
  ```bash
  docker ps
### Troubleshooting & Adjustments
- Restarted services when the container failed to start.
- Verified port mappings and adjusted firewall/network configs as needed.
- Cleaned up containers/images when misconfigurations occurred.
- Retested until OpenVAS UI was accessible via the mapped port.

---

### ✅ Outcome
- Successfully installed and configured Docker in a Kali environment.
- Deployed OpenVAS within a container using the correct image and port mappings.
- Overcame installation and configuration issues by updating packages, restarting services, and re-running containers.
- Gained hands-on experience with containerized deployments, service management, and troubleshooting.

---

### 🧩 Skills Demonstrated
- Installing and configuring Docker (`docker.io`)
- Managing services with `systemctl`
- Pulling and running containers from Docker Hub
- Configuring port mappings for container access
- Troubleshooting installation and container runtime issues
- Deploying a security tool (OpenVAS) in a containerized environment

---

### 🗒️ Note
This project displays my end-to-end setup of Docker to deploy OpenVAS. This included installing docker.io, enabling Docker services with systemctl, pulling the correct image, and configuring port mappings. It also demonstrates my ability to troubleshoot complex installations, work with containers, and successfully deploy security tools in a lab environment. - 09/07/2025




