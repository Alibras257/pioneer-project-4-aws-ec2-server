# AWS EC2 Setup Walkthrough

## Overview
This document explains how the AWS EC2 server was launched, secured, accessed, and administered for Pioneer DevOps Project 4.

## 1. Launch EC2 Instance
An EC2 instance was launched from the AWS Management Console.

### Configuration used
- **Instance Name:** pioneer-project-4-server
- **AMI:** Amazon Linux 2023
- **Instance Type:** t2.micro / t3.micro
- **Storage:** default root volume
- **Network:** default VPC and subnet

## 2. Create and Use a Key Pair
A new SSH key pair was created during instance launch.

### Key Pair Notes
- key type: RSA
- file format: `.pem`
- the private key was downloaded and stored locally
- the private key was not uploaded to GitHub

## 3. Configure Security Group
A Security Group was configured to allow secure access to the instance.

### Inbound Rule
- **Type:** SSH
- **Protocol:** TCP
- **Port:** 22
- **Source:** My IP

### Why this is secure
Restricting SSH access to **My IP** prevents open public access from all internet addresses and reduces the attack surface.

## 4. Connect to the Server with SSH
The public IPv4 address of the running EC2 instance was used for SSH access.

### Command used
```bash
chmod 400 pioneer-project-4-key.pem
ssh -i pioneer-project-4-key.pem ec2-user@<public-ip-address>
5. Perform Basic Linux Administration
Update the system
bash
sudo dnf update -y
Install a package
The tree package was installed:

bash
sudo dnf install -y tree
6. Create a New Linux User
A new user named devopsuser was created with:

bash
sudo adduser devopsuser
7. Verify the User
The new user was verified using:

bash
id devopsuser
8. Evidence Captured
Screenshots were taken for:

EC2 instance running state
EC2 instance details
Security Group inbound rules
SSH terminal access
package installation
user verification
9. Security Considerations
The following security practices were followed:

private key file was kept local only
only port 22 was opened
SSH access was restricted to a trusted IP address
no credentials were committed to version control
Conclusion
The AWS EC2 server was successfully launched, secured, accessed through SSH, and configured with a software package and a new Linux user.