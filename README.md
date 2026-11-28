# SWYNEX Cloud Architecture Outline

## 1. Overview
A simple, scalable web application hosted on the cloud (AWS).

## 2. Architecture Layers
- **Users**: Access the app through a browser or mobile.
- **DNS (Route 53)**: Maps the domain name to the application.
- **CDN (CloudFront)**: Delivers static content fast.
- **Load Balancer (ELB)**: Distributes traffic across servers.
- **Compute (EC2 / Auto Scaling)**: Runs the application and scales with traffic.
- **Database (RDS)**: Stores application data.
- **Storage (S3)**: Stores files, images and backups.
- **Monitoring (CloudWatch)**: Tracks performance and logs.
- **Security (IAM, Security Groups)**: Controls access.

## 3. Request Flow
User -> Route 53 -> CloudFront -> Load Balancer -> EC2 servers -> RDS database / S3 storage

## 4. Key Benefits
- Scalability: servers increase or decrease with traffic.
- High availability: multiple servers, so no single point of failure.
- Security: access controlled by IAM and firewalls.
- Cost efficient: pay only for what is used.

## 5. Learnings
Understood how different cloud services work together to build a reliable, scalable application.
