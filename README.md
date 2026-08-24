🚀 VProfile Infrastructure Automation & Application Deployment

This project demonstrates how to provision and deploy a complete multi-tier enterprise application environment using Infrastructure as Code (IaC) principles with Vagrant and automated provisioning scripts.

From a DevOps perspective, the objective is not just to deploy an application but to automate the entire infrastructure lifecycle including server provisioning, middleware installation, application deployment, service configuration, and environment setup.

The environment consists of multiple Virtual Machines provisioned automatically using Vagrant, where each VM is responsible for a specific infrastructure component such as NGINX, Apache Tomcat, MySQL, RabbitMQ, and Memcached.

🎯 Project Goal

Build a production-like environment where infrastructure provisioning and application deployment are fully automated.

Instead of manually installing software on servers, the entire stack can be created with a single command:

vagrant up

This approach follows Infrastructure as Code practices and ensures consistency, repeatability, and faster environment creation.

🏗️ What This Project Demonstrates

Infrastructure as Code (IaC)
Automated VM provisioning using Vagrant
Reproducible environments
Consistent infrastructure setup

Configuration Management
Automated installation of middleware components
Service configuration using Shell Scripts
Infrastructure bootstrapping

Application Deployment
Automated Java application build
WAR deployment to Tomcat
Service startup and validation

DevOps Automation
Zero manual server configuration
Automated dependency installation
Automated environment provisioning

Production Concepts
Reverse Proxy Architecture
Load Balancing
Distributed Caching
Message Queues
Database Integration

## Architecture

The application follows a distributed multi-tier architecture designed for scalability and high availability.

```text
Users
  |
  v
+----------------------+
|        NGINX         |
| Load Balancer        |
| Reverse Proxy        |
+----------+-----------+
           |
           v
+----------------------+
|   Apache Tomcat      |
|   Java Application   |
+----+------------+----+
     |            |
     |            |
     v            v
+---------+  +---------+
|RabbitMQ |  |Memcached|
+----+----+  +----+----+
     \           /
      \         /
       \       /
        v     v
      +---------+
      |  MySQL  |
      +---------+

🚀 Automated Deployment Workflow

Step 1 - Infrastructure Provisioning
Vagrant creates the required virtual machines and networking configuration automatically.

Step 2 - Service Installation
Provisioning scripts install:
NGINX
Apache Tomcat
Java
Maven
MySQL
RabbitMQ
Memcached

Step 3 - Application Build
The Tomcat provisioning process:
Installs Java
Installs Maven
Clones application source code
Builds application using Maven
Generates WAR artifact
Deploys WAR into Tomcat server
Tomcat provisioning includes automated Maven build and WAR deployment.

Step 4 - Service Configuration
Infrastructure services are configured automatically:
NGINX Reverse Proxy
RabbitMQ Users & Permissions
MySQL Database Setup
Memcached Configuration

Step 5 - Application Startup
All services are started and enabled automatically.

