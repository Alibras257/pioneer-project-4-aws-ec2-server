# Architecture Diagram

## Overview
This document describes the cloud architecture used for Pioneer DevOps Project 4.

## Text-Based Diagram

```text
+----------------------+
|    Local Machine     |
|   SSH Client/User    |
+----------+-----------+
           |
           | SSH (Port 22)
           |
           v
+------------------------------+
|       AWS Security Group     |
|  Inbound: TCP 22 from My IP  |
+--------------+---------------+
               |
               v
+------------------------------+
|         AWS EC2 Instance     |
|      Amazon Linux Server     |
|                              |
|  - tree package installed    |
|  - devopsuser created        |
+------------------------------+
Components
Local Machine
Used to connect remotely to the EC2 instance through SSH.

Security Group
Acts as a virtual firewall controlling inbound access to the EC2 instance.

EC2 Instance
The Linux cloud server provisioned on AWS for administration and testing.

Security Design
SSH access only
inbound traffic restricted to My IP
private key stored locally
no secrets committed to GitHub
Optional Visual Diagram
A graphical diagram image can also be added in this folder, such as:

bash
diagrams/ec2-architecture.png