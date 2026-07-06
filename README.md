# Pioneer DevOps - Launch and Secure Your First Cloud Server

## Project Overview
This project demonstrates how to launch, secure, and administer a Linux server on AWS EC2. The project covers EC2 provisioning, key pair generation, Security Group configuration, SSH access, package installation, Linux user creation, and documentation of the cloud setup.

## Project Goals
- Provision a virtual server using AWS EC2
- Configure secure access using Security Groups
- Connect remotely using SSH
- Perform basic Linux administration
- Install a software package
- Create a new Linux user
- Document the setup process and architecture

## Repository Structure

```bash
pioneer-project-4-aws-ec2-server/
├── diagrams/
│   └── architecture-diagram.md
├── docs/
│   └── setup-walkthrough.md
├── screenshots/
│   ├── ec2-instance-running.png
│   ├── ec2-instance-details.png
│   ├── security-group-rules.png
│   ├── ssh-access-terminal.png
│   ├── package-installation.png
│   └── user-verification.png
├── .gitignore
└── README.md
AWS Resources Used
Amazon EC2
Security Group
SSH Key Pair
Configuration Summary
Cloud Provider: AWS
Service: EC2
Operating System: Amazon Linux 2023
Instance Type: t2.micro or t3.micro
Access Method: SSH
Installed Package: tree
Created User: devopsuser
Tasks Completed
Launched an AWS EC2 instance using a Linux AMI
Configured a Security Group to allow SSH access securely
Connected to the instance using SSH and a key pair
Installed a software package on the server
Created a new Linux user
Created architecture documentation
Captured screenshots of the setup and access
Security Best Practices Used
Only SSH access was allowed
Port 22 was restricted to My IP
The private key file (.pem) was not uploaded to GitHub
No unnecessary ports were opened
Documentation
docs/setup-walkthrough.md contains the full setup steps
diagrams/architecture-diagram.md contains the architecture description
screenshots/ contains proof of implementation
Important Note
This repository does not contain private keys, passwords, or AWS credentials.

Author
Ibraheem Aloyinlapa