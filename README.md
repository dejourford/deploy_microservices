# Deploy Microservices on Amazon EKS

## Objective
This project sets up an Amazon EKS (Elastic Kubernetes Service) cluster to deploy containerized applications using Helm, a package manager for Kubernetes. The goal is to modernize application deployment by leveraging managed Kubernetes for better scalability, management, and security.

The deployment includes installing required tools, provisioning an EKS cluster, and deploying a WordPress microservice that dynamically scales based on user traffic.

## Tools Used
- **AWS EKS** — Managed Kubernetes service
- **Helm** — Kubernetes package manager
- **kubectl** — Kubernetes CLI
- **eksctl** — EKS cluster provisioning tool
- **Docker** — Containerization
- **Terraform** — Infrastructure as Code

## Architecture
- **Cloud Provider:** AWS
- **Kubernetes:** Amazon EKS
- **Package Manager:** Helm
- **Application:** WordPress
- **Infrastructure as Code:** Terraform/eksctl

## Procedure

1. Install required tools (kubectl, eksctl, Helm)
![Install Tools](screenshots/install_tools.png)

2. Configure AWS CLI credentials
![AWS CLI Config](screenshots/aws_cli.png)

3. Provision EKS cluster using eksctl
![EKS Cluster](screenshots/eks_cluster.png)

4. Verify cluster connectivity
![Cluster Nodes](screenshots/cluster_nodes.png)

5. Add Helm repositories
![Helm Repos](screenshots/helm_repos.png)

6. Deploy WordPress using Helm
![Helm Deploy](screenshots/helm_deploy.png)

7. Verify deployment and pods are running
![Pods Running](screenshots/pods_running.png)

8. Access WordPress via load balancer URL
![Load Balancer](screenshots/load_balancer.png)

9. Configure WordPress site
![WordPress Setup](screenshots/wordpress_setup.png)

## Results
*To be completed.*

## Lessons Learned
*To be completed.*
