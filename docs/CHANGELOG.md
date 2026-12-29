# Changelog

## v0.1.0

### Added

- Initialized GitHub repository
- Created project directory structure
- Created Terraform module structure
- Created Ansible role structure
- Created Kubernetes manifests directory
- Created Helm directory
- Added initial documentation
- Implemented IAM module
- Began Networking module

# Changelog

## v0.2.0

### Added

- Terraform IAM module
- Terraform Networking module
- VPC
- Internet Gateway
- Public Subnets
- Private Subnets
- NAT Gateway
- Route Tables
- Route Table Associations

### Validation

- terraform fmt
- terraform validate
- terraform plan
- terraform apply

## v0.3.0

### Added

- Security Module
- EKS Cluster Security Group
- Worker Node Security Group
- Security Group Rules

### Validation

- terraform fmt
- terraform validate
- terraform plan
- terraform apply

# v1.1.0

## Added
- Dedicated IRSA module
- Dedicated Add-ons module
- Terraform-managed IAM OIDC Provider
- Terraform-managed Amazon EBS CSI Driver
- gp3 StorageClass

## Changed
- Refactored Terraform into smaller modules
- Improved dependency graph
- Simplified EKS architecture

## Fixed
- Eliminated manual IRSA setup
- Eliminated EBS CSI Driver CrashLoopBackOff
- Fixed PersistentVolume provisioning


# v1.2.0

## Added

- Enabled all five Amazon EKS control-plane logging types.
- Configured CloudWatch log retention to 7 days.
- Installed Amazon CloudWatch Observability add-on.
- Configured CloudWatch Agent and Fluent Bit on EKS worker nodes.
- Installed Prometheus using kube-prometheus-stack Helm chart.
- Installed Grafana for Kubernetes metrics visualization.
- Installed Argo CD for GitOps continuous delivery.
- Connected Argo CD to the GitHub repository.
- Created manual GitOps synchronization demonstration.
- Created automated GitOps synchronization demonstration.
- Added gitops/automated-demo/configmap.yaml.
- Verified automated ConfigMap deployment and Argo CD resource tracking.

## Validation

- Verified CloudWatch control-plane log group and log streams.
- Verified CloudWatch Agent and Fluent Bit DaemonSets.
- Verified Prometheus and Grafana pods.
- Verified Argo CD components.
- Verified manual synchronization of Kubernetes resources.
- Verified automated synchronization from GitHub commit 230fc10.
- Verified ConfigMap deployment using kubectl.
- Verified Argo CD application status: Synced and Healthy.

## Known Limitations

- WordPress is not application-ready because database integration was excluded.
- WordPress HPA CPU metrics remain unavailable while its target pods are unready.
- Siege testing against WordPress produced zero successful transactions.
- Helm OCI chart was not independently scanned by Trivy.
- CloudWatch IAM policy attachment and observability add-on installation were performed using AWS CLI.

## Operational Notes

- CloudWatch log retention configured for 7 days.
- Prometheus retention configured for 7 days.
- Grafana and Argo CD were accessed using Kubernetes port forwarding.
- AWS infrastructure teardown is planned after documentation and GitHub updates.
 
