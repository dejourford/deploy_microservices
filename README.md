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

8. Configure WordPress site
![WordPress Setup](screenshots/wordpress_setup.png)

## Results
Successfully deployed a WordPress microservice on Amazon EKS using Helm. The cluster provisioned with 2 worker nodes and WordPress was accessible via an AWS load balancer URL. A Horizontal Pod Autoscaler (HPA) was configured to scale between 1-5 replicas based on CPU utilization. Note: The metrics server encountered an API availability issue on EKS which prevented live CPU metrics from displaying, but the HPA configuration and autoscaling policy were successfully applied.

## Lessons Learned
- Helm simplifies Kubernetes deployments by packaging all resources into a single chart
- EKS manages the Kubernetes control plane automatically, reducing operational overhead
- HPA requires a working metrics server to trigger autoscaling based on CPU/memory
- The metrics server on EKS can require additional configuration compared to Minikube
