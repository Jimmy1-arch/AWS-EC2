# AWS EC2 – Website Hosting

## Overview
AWS EC2 (Elastic Compute Cloud) is a cloud computing service that provides virtual servers for hosting websites, web applications, APIs and backend services. It allows developers to deploy applications without maintaining physical servers.

## Architecture
`User → Browser → Internet → Public IP → Security Group → EC2 → Ubuntu → Nginx → Website`

## Deployment Steps

1. **Create AWS Account** – Access the AWS Management Console.
2. **Launch EC2 Instance** – Configure an Ubuntu 24.04 LTS virtual server.
3. **Configure Security Groups** – Allow SSH (22), HTTP (80) and HTTPS (443).
4. **Connect Through SSH** – Securely access the Ubuntu server using a `.pem` key.
5. **Update Ubuntu** – Install the latest available package updates.
6. **Install Nginx** – Configure Nginx as the web server.
7. **Deploy Website** – Upload website files to `/var/www/html/`.
8. **Access Website** – Open the EC2 public IP address in a browser.

## Hosting Technologies

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud virtual server |
| Ubuntu | Server operating system |
| SSH | Secure remote connection |
| Security Groups | Network firewall |
| Nginx | Web server |
| Node.js | Backend application runtime |
| PM2 | Node.js process management |
| Docker | Application containerization |

## React & Node.js Deployment

- Clone the project from GitHub.
- Install dependencies using `npm install`.
- Build React applications using `npm run build`.
- Configure Nginx to serve frontend files.
- Run Node.js applications using PM2.
- Configure Nginx as a reverse proxy for backend APIs.

## Domain & HTTPS Configuration

- Connect a custom domain using DNS A records.
- Allocate an Elastic IP for a persistent public IPv4 address.
- Configure Nginx for the domain.
- Enable HTTPS using an SSL certificate.

## Docker Integration

Docker packages applications and their dependencies into containers, ensuring consistent deployment environments. Docker containers can run on an EC2 instance alongside services such as Node.js, MySQL and Redis.

## Key Learning Outcomes

- Understanding cloud computing and AWS EC2.
- Launching and configuring Ubuntu servers.
- Connecting to cloud servers through SSH.
- Configuring firewall rules and network access.
- Hosting websites using Nginx.
- Deploying React and Node.js applications.
- Understanding domain configuration and HTTPS.
- Introduction to Docker-based deployment.

---
**Note:** AWS EC2 hosting may incur charges depending on instance type, storage, data transfer and account eligibility. Always terminate unused resources.
