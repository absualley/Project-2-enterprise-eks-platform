
# Project Roadmap

## Completed

### Infrastructure
- Repository initialization and project structure
- Terraform IAM, networking, security, EKS, and supporting modules
- VPC with public and private subnets across two Availability Zones
- Amazon EKS 1.33 cluster
- Managed node group with two worker nodes
- IAM roles, IRSA, and EBS CSI support

### Automation and Deployment
- Ansible administration tooling
- Kubernetes namespace and gp3 StorageClass configuration
- Helm WordPress chart deployment
- Horizontal Pod Autoscaler configuration
- Trivy security scanning of infrastructure and Kubernetes configuration

### Monitoring and GitOps
- Amazon CloudWatch control-plane logging
- CloudWatch Observability add-on
- Prometheus metrics collection
- Grafana dashboards
- Argo CD installation and GitHub repository integration
- Manual GitOps application synchronization
- Automated GitOps ConfigMap deployment and verification

### Documentation
- Architecture documentation
- Deployment guide
- Changelog
- Troubleshooting and project notes

## Known Limitations

- WordPress was deployed but did not become application-ready because database integration was excluded.
- No MariaDB or Amazon RDS database was provisioned.
- HPA CPU utilization could not be validated for the unready WordPress pods.
- Siege testing produced zero successful transactions.
- The automated GitOps demonstration ConfigMap was verified; its namespace was created manually.

## Future Enhancements

- Terraform remote state with an S3 backend and state locking
- GitHub Actions CI/CD pipeline improvements
- Automated Terraform and Trivy checks in CI
- Expanded CloudWatch dashboards and alarms
- Prometheus alerting and Grafana dashboard improvements
- Argo CD application health and deployment automation
- Repeat application performance testing after a database-backed WordPress deployment is available

## Project Completion

The infrastructure, automation, monitoring, GitOps demonstrations, and core documentation have been completed.

**Application status:** WordPress application readiness and performance testing remain incomplete because database integration is outside the project scope.

