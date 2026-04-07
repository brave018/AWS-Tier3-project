# 🚀 AWS 3-Tier Web Application Deployment

This project demonstrates the design and deployment of a **scalable 3-tier web architecture on AWS**, consisting of Web, Application, and Database layers. The system is built within a custom **Amazon VPC** spanning multiple Availability Zones to ensure **high availability and fault tolerance**.

The **Web Tier** is hosted on EC2 instances in public subnets and serves the frontend using Nginx. The **Application Tier** runs a Node.js backend on EC2 instances in private subnets, handling business logic and API requests. The **Database Tier** uses **Amazon RDS MySQL** with a read replica for reliability (used instead of Aurora due to Free Tier constraints).

Traffic is distributed using an **Application Load Balancer (ALB)**, while **NAT Gateway** enables secure outbound access for private instances. **IAM roles** and **AWS Systems Manager** are used for secure, SSH-free access and configuration management.

Through this project, I gained hands-on experience in **cloud architecture, networking (VPC, subnets, routing), load balancing, and debugging real-world deployment issues**. Key challenges included resolving connectivity issues, fixing misconfigured security groups, adapting outdated documentation, and ensuring proper communication between tiers.

This project reflects practical skills in building secure, scalable, and production-ready cloud systems.

Reference Document:  https://catalog.us-east-1.prod.workshops.aws/workshops/85cd2bb2-7f79-4e96-bdee-8078e469752a/en-US
reference github repo:  https://github.com/aws-samples/aws-three-tier-web-architecture-workshop?tab=readme-ov-file