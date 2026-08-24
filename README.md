VProfile - Multi-Tier Enterprise Web Application
📌 Project Overview

VProfile is a production-style multi-tier Java web application designed to demonstrate modern enterprise application deployment using a distributed architecture. The project showcases how multiple infrastructure components work together to deliver a scalable, highly available, and performant web application.

The application follows a classic three-tier architecture consisting of:

Presentation Layer (Nginx)
Application Layer (Apache Tomcat)
Data Layer (MySQL)
Caching Layer (Memcached)
Messaging Layer (RabbitMQ)

This project is provisioned and automated using shell scripts and Vagrant, making it suitable for DevOps, Cloud, Linux Administration, and Java Application Deployment learning.\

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
```

### Components

#### NGINX
- Load Balancer
- Reverse Proxy
- SSL Termination
- Traffic Routing

#### Apache Tomcat
- Hosts the Java application
- Processes business requests
- Integrates with backend services

#### RabbitMQ
- Asynchronous message processing
- Event-driven communication
- Reliable message delivery

#### Memcached
- Distributed in-memory cache
- Faster application response
- Reduced database load

#### MySQL
- Persistent data storage
- Transaction management
- Application data repository

🚀 Technology Stack
Component	Technology
Frontend Access	Nginx
Application Server	Apache Tomcat 10
Backend Language	Java
Build Tool	Maven
Database	MySQL / MariaDB
Cache	Memcached
Message Queue	RabbitMQ
Provisioning	Shell Scripts
Virtualization	Vagrant
OS	CentOS / Rocky Linux / Ubuntu
📂 Project Structure
vprofile-project/
│
├── Vagrantfile
├── application.properties
│
├── provisioning/
│   ├── nginx.sh
│   ├── tomcat.sh
│   ├── mysql.sh
│   ├── memcache.sh
│   ├── rabbitmq.sh
│   └── backend.sh
│
├── src/
│   ├── main/
│   └── test/
│
└── README.md
⚙️ Infrastructure Components
1. Nginx Reverse Proxy

Nginx acts as the frontend entry point and forwards client requests to the Tomcat application server through an upstream configuration.

Responsibilities

Reverse Proxy
Load Distribution
SSL Termination (can be enabled)
Static Content Delivery
2. Apache Tomcat

Tomcat hosts and runs the Java web application. The deployment script installs Java 17, Tomcat 10, Maven, builds the application WAR, and deploys it automatically.
Responsibilities

Execute Java Application
Process Business Logic
Handle User Requests
Connect with Backend Services
3. MySQL Database

The application stores persistent business data in MySQL/MariaDB. The provisioning script creates the database, users, and imports initial data.

Responsibilities

Data Persistence
Transaction Management
User Information Storage
4. Memcached

Memcached provides in-memory caching to reduce database calls and improve application response times. Configuration includes active and standby cache hosts.

Benefits

Faster Response Time
Reduced Database Load
Improved Scalability
5. RabbitMQ

RabbitMQ enables asynchronous communication between application components. The application is configured to connect to a RabbitMQ broker running on port 5672.

Use Cases

Background Processing
Event-Driven Communication
Decoupled Services
Message Reliability