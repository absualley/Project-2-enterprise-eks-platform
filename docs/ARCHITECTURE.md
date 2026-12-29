
# Architecture

## Overview

This project provisions an enterprise-style Amazon Elastic Kubernetes
Service (EKS) platform on AWS using Infrastructure as Code (Terraform),
configuration management (Ansible), Kubernetes package management
(Helm), and Kubernetes manifests.

The platform provisions a Kubernetes cluster across two Availability
Zones, configures persistent storage using the Amazon EBS CSI Driver
with IAM Roles for Service Accounts (IRSA), and deploys WordPress
Kubernetes resources using Helm.

The platform also includes security scanning, CloudWatch observability,
Prometheus metrics collection, Grafana visualization, and Argo CD
GitOps continuous delivery.

**Application limitation:** Database integration was intentionally
excluded. WordPress resources were deployed, but the WordPress
application is not operational without a database.

---

# High-Level Architecture

```text
                         Internet
                             |
                     Internet Gateway
                             |
              +--------------+--------------+
              |                             |
       Public Subnet (AZ-1)         Public Subnet (AZ-2)
              |
         NAT Gateway
        (Elastic IP)
              |
      Private Route Table
              |
      +-------+-----------------------------+
      |                                     |
Private Subnet (AZ-1)              Private Subnet (AZ-2)
      |                                     |
      +--------- EKS Managed Node Group ----+
                             |
                       Amazon EKS
                             |
       +---------------------+----------------------+
       |                     |                      |
  WordPress Helm          Monitoring             GitOps
       |                     |                      |
  Kubernetes HPA       Prometheus/Grafana        Argo CD
       |                     |
  gp3 StorageClass      CloudWatch
       |
  EBS CSI Driver
       |
  Persistent EBS Volumes
```

---

# Infrastructure Components

## Terraform Modules

The infrastructure is organized into reusable Terraform modules.

### IAM Module

Creates:

- Amazon EKS Cluster IAM Role
- Amazon EKS Node IAM Role
- IAM Roles for Service Accounts (IRSA)
- Amazon EBS CSI Driver IAM Role

### Networking Module

Creates:

- VPC
- Internet Gateway
- NAT Gateway
- Elastic IP
- Public Route Tables
- Private Route Tables
- Two Public Subnets
- Two Private Subnets

### Security Module

Creates:

- Amazon EKS Cluster Security Group
- Worker Node Security Group
- Required ingress and egress rules

### Amazon EKS Module

Creates:

- Amazon EKS Cluster
- Managed Node Group
- Amazon EBS CSI Driver Add-on
- EKS control-plane logging configuration

---

# Kubernetes Components

The Kubernetes platform includes:

- Amazon EKS
- Managed Node Group
- Amazon EBS CSI Driver
- gp3 StorageClass
- Persistent Volumes
- Persistent Volume Claims
- Metrics Server
- Horizontal Pod Autoscaler
- WordPress Helm deployment resources
- Prometheus
- Grafana
- Argo CD

---

# Configuration Management

Ansible automates installation and configuration of:

- AWS CLI
- kubectl
- Helm
- Amazon EKS utilities

---

# Application Deployment

Applications and platform services are deployed using Helm and
Kubernetes manifests.

### WordPress

- Bitnami WordPress Helm chart
- Kubernetes Deployment
- LoadBalancer Service
- Persistent storage configuration
- Horizontal Pod Autoscaler

Database provisioning and integration are outside this project's scope.
Consequently, WordPress pods are not application-ready.

### Persistent Storage

Persistent storage is dynamically provisioned through the Amazon
EBS CSI Driver using the default gp3 StorageClass.

The StorageClass uses:

- EBS CSI provisioner
- gp3 volume type
- ext4 filesystem
- WaitForFirstConsumer volume binding
- Volume expansion enabled

---

# Monitoring and Observability

## Amazon CloudWatch

CloudWatch provides EKS control-plane logging and worker-node
observability.

Enabled control-plane log types:

- API
- Audit
- Authenticator
- Controller Manager
- Scheduler

The Amazon CloudWatch Observability add-on provides:

- CloudWatch Agent
- Fluent Bit
- Worker-node metrics and log collection

CloudWatch log retention was configured for seven days.

## Prometheus

Prometheus was installed using the
kube-prometheus-stack Helm chart.

It collects Kubernetes and infrastructure metrics.

## Grafana

Grafana provides dashboards for visualizing metrics collected
by Prometheus.

Grafana was accessed through Kubernetes port forwarding during
the project demonstration.

---

# GitOps Continuous Delivery

Argo CD was installed in the EKS cluster and connected to the
project GitHub repository.

Two synchronization approaches were demonstrated.

### Manual Synchronization

Argo CD monitors the Kubernetes directory in GitHub.
An administrator reviews detected differences and manually
initiates synchronization.

### Automated Synchronization

A ConfigMap manifest was committed and pushed to GitHub.

Argo CD detected the repository change and automatically
deployed the ConfigMap into the gitops-demo namespace.

Deployment was verified using kubectl and the Argo CD
tracking annotation.

---

# Security Architecture

Security features include:

- IAM Roles for Service Accounts (IRSA)
- Private worker nodes
- Security Groups
- IAM roles and policies
- Private subnets for Kubernetes worker nodes
- NAT Gateway for outbound Internet access
- AWS KMS encryption configuration
- Terraform and Kubernetes configuration scanning with Trivy

Security group egress restrictions remain a future improvement.

---

# High Availability and Scaling

The platform infrastructure uses:

- Two Availability Zones
- Multiple worker nodes
- Managed Node Groups
- Kubernetes LoadBalancer Service
- Horizontal Pod Autoscaler

The HPA was configured with a minimum of two and maximum of five
WordPress replicas, targeting 70% CPU utilization.

CPU-based application scaling could not be validated because
the WordPress pods were not ready.

---

# Key Technologies

- AWS
- Amazon EKS
- Terraform
- Ansible
- Kubernetes
- Helm
- Trivy
- Amazon EBS CSI Driver
- IRSA
- Metrics Server
- Horizontal Pod Autoscaler
- Amazon CloudWatch
- Prometheus
- Grafana
- Argo CD
- GitHub

