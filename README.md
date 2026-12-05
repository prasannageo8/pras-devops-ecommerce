# Java E-Commerce – DevOps & AWS Cloud Project

## Project Overview

This project demonstrates the implementation of a real-world DevOps workflow around an existing Java Spring Boot e-commerce application.

The focus is on application builds, containerization, CI/CD automation, cloud infrastructure provisioning, deployment and operational reliability.

The application source code is obtained from an existing open-source repository. The DevOps infrastructure and automation are implemented as part of this project.

## Technology Stack

- Java 21
- Spring Boot
- Maven
- Git and GitHub
- Docker
- Jenkins
- AWS
- Terraform
- Ansible
- Kubernetes
- Prometheus and Grafana

## Project Architecture

Developer → GitHub → Jenkins → Maven Build → Docker Image → Amazon ECR → Kubernetes / AWS Deployment

## Repository Structure

- `src/` – Java application source
- `docker/` – Container configuration
- `jenkins/` – CI/CD pipeline
- `scripts/` – Automation scripts
- `terraform/` – Infrastructure as Code
- `ansible/` – Configuration management
- `kubernetes/` – Deployment manifests
- `monitoring/` – Monitoring configuration
- `security/` – Security configurations
- `docs/` – Project documentation

## Local Application Setup

Prerequisites:
- JDK 21
- Maven
- Git

Build:

```bash
mvn clean package
```

Run:

```bash
java -jar target/<application-jar-name>.jar
```

Access:

`http://localhost:8080`

## Current Progress

### Day 1 – Completed
- Cloned the existing Java application.
- Configured Java 21.
- Verified Maven build.
- Generated executable JAR.
- Started the Spring Boot application.
- Verified Java process and port 8080.
- Confirmed HTTP 200 response.

### Upcoming Activities
- Docker containerization
- Jenkins CI/CD pipeline
- AWS infrastructure provisioning
- Automated deployment
- Kubernetes deployment
- Monitoring and logging

## Project Objective

Build practical DevOps and Cloud Engineering experience through implementation of an automated application delivery workflow.

**Note:** This is a learning and portfolio project. Production deployment and security controls will be implemented and validated progressively.