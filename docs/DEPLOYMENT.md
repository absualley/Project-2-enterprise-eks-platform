
# Deployment Guide

## 1. Project Overview

This guide documents the deployment of the enterprise EKS platform in AWS using Terraform, Ansible, Kubernetes, Helm, and GitOps.

**AWS Region:** `us-east-1`

**EKS Cluster:** `project-2-enterprise-eks-platform`

**Kubernetes Version:** `1.33`

## 2. Prerequisites

- AWS CLI configured with appropriate permissions
- Terraform installed
- Ansible installed
- kubectl installed
- Helm installed
- Git installed

## 3. Provision AWS Infrastructure

From the repository root:

```bash
cd terraform
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Terraform successfully provisioned the AWS infrastructure, including the VPC, subnets, networking, IAM resources, EKS cluster, and managed node group.

## 4. Configure Kubernetes Access

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name project-2-enterprise-eks-platform

kubectl get nodes
kubectl get namespaces
```

Two worker nodes were verified as Ready.

## 5. Configure Cluster Tools

Ansible was used to configure the administration environment with AWS CLI, kubectl, Helm, and supporting EKS tools.

## 6. Deploy Kubernetes Resources

The project includes Kubernetes namespace, gp3 StorageClass, and Horizontal Pod Autoscaler configuration.

Helm was used to deploy the WordPress chart and its Kubernetes resources.

**Application limitation:** WordPress was not fully operational because database integration was intentionally excluded from this project. No MariaDB or RDS database was provisioned.

## 7. Monitoring and Observability

The following components were installed and configured:

- Amazon CloudWatch EKS control-plane logging
- Amazon CloudWatch Observability add-on
- Prometheus for metrics collection
- Grafana for metrics visualization

CloudWatch control-plane logs were configured with seven-day retention. Prometheus retention was configured for seven days.

Grafana was accessed locally using Kubernetes port forwarding:

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

## 8. GitOps with Argo CD

Argo CD was installed and connected to the GitHub repository.

Two GitOps applications were configured:

- `wordpress-platform-config` — manually synchronized Kubernetes configuration.
- `gitops-automated-demo` — automated synchronization of a demonstration ConfigMap.

The automated ConfigMap deployment was verified in the `gitops-demo` namespace. The namespace itself was created manually before Argo CD synchronized the ConfigMap.

## 9. Validation and Known Limitations

- Terraform validation and infrastructure provisioning completed successfully.
- Two EKS worker nodes were verified Ready.
- CloudWatch, Prometheus, Grafana, and Argo CD components were deployed.
- The automated GitOps ConfigMap was verified.
- WordPress application readiness was not achieved because no database was configured.
- HPA CPU utilization remained unavailable for the unready WordPress pods.
- The Siege test produced zero successful transactions; application load performance was therefore not validated.

## 10. Infrastructure Cleanup

After documentation and Git changes are complete, destroy the Terraform-managed infrastructure to avoid ongoing AWS charges.

From the repository root:

```bash
terraform -chdir=terraform destroy
```

Review the destruction plan before confirming with `yes`.

After Terraform completes, inspect for any remaining billable resources, including CloudWatch log groups, EBS volumes, load balancers, NAT gateways, and Elastic IP addresses.

