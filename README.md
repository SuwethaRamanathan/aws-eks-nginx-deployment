# AWS EKS NGINX Deployment using Kubernetes LoadBalancer

## 📌 Project Overview

This project demonstrates the deployment of an NGINX web application on **Amazon Elastic Kubernetes Service (EKS)** using Kubernetes.

The application is deployed inside an EKS cluster and exposed to the internet using a Kubernetes Service of type `LoadBalancer`, which provisions an AWS Classic Load Balancer to handle external traffic.

The project covers the complete deployment workflow, starting from setting up an Ubuntu EC2 instance and installing the required tools to creating an EKS cluster, deploying NGINX, and accessing the application through a public endpoint.

This is a hands-on cloud and DevOps project focused on understanding Kubernetes orchestration and AWS infrastructure.

## 🎯 Project Objectives

- Understand the fundamentals of Amazon EKS and Kubernetes.
- Set up an Ubuntu EC2 instance for cluster management.
- Install and configure AWS CLI, kubectl, and eksctl.
- Create and manage an Amazon EKS cluster.
- Deploy an NGINX application using Kubernetes Deployment.
- Expose the application using a Kubernetes LoadBalancer Service.
- Access the deployed NGINX application through a public endpoint.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Provides the Ubuntu environment for deployment |
| Amazon EKS | Managed Kubernetes service |
| Kubernetes | Container orchestration |
| NGINX | Web server application |
| AWS CLI | AWS resource management |
| kubectl | Kubernetes cluster management |
| eksctl | EKS cluster creation and management |
| AWS Classic Load Balancer | Exposes the application to external traffic |
| Ubuntu | Operating system |

## 🏗️ Architecture Diagram

The following diagram illustrates the overall architecture of the project.

```mermaid
flowchart TD
    A["Developer / Administrator"] --> B["Ubuntu EC2 Instance"]
    B --> C["AWS CLI / kubectl / eksctl"]
    C --> D["Amazon EKS Cluster"]
    D --> E["Kubernetes Deployment"]
    E --> F["NGINX Pods"]
    G["Internet User"] --> H["AWS Classic Load Balancer"]
    H --> I["Kubernetes LoadBalancer Service"]
    I --> F
```

## ⚙️ Project Workflow

The project was implemented through the following steps:

1. **EC2 Instance Setup** – Launched an Ubuntu EC2 instance to manage the Kubernetes deployment.

2. **Tool Installation** – Installed AWS CLI, kubectl, and eksctl.

3. **EKS Cluster Creation** – Created an Amazon EKS cluster using eksctl.

4. **Cluster Configuration** – Configured kubectl to communicate with the EKS cluster.

5. **NGINX Deployment** – Created a Kubernetes Deployment to run the NGINX application.

6. **LoadBalancer Configuration** – Created a Kubernetes Service with type `LoadBalancer`.

7. **External Access** – Retrieved the LoadBalancer endpoint and accessed the NGINX application through a web browser.

## 📂 Repository Structure

```text
aws-eks-nginx-deployment/
│
├── README.md
├── INSTALLATION.md
├── ARCHITECTURE.md
├── TROUBLESHOOTING.md
├── LICENSE
├── .gitignore
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── diagrams/
│   └── architecture.png
│
└── screenshots/
    ├── 01-ec2-instance.png
    ├── 02-aws-cli-installation.png
    ├── 03-kubectl-installation.png
    ├── 04-eksctl-installation.png
    ├── 05-eks-cluster-creation.png
    ├── 06-cluster-nodes.png
    ├── 07-nginx-deployment.png
    ├── 08-nginx-pods.png
    ├── 09-loadbalancer-service.png
    └── 10-nginx-homepage.png
```

## 📸 Project Implementation Screenshots

Screenshots of the implementation are available in the `screenshots/` directory.

They document the major stages of the project, including:

- EC2 instance creation.
- Installation of required tools.
- EKS cluster creation.
- Kubernetes node and pod verification.
- NGINX deployment.
- LoadBalancer service creation.
- Successful access to the NGINX web page.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Working with AWS cloud infrastructure.
- Understanding managed Kubernetes services.
- Creating and managing EKS clusters.
- Deploying applications using Kubernetes YAML manifests.
- Understanding Kubernetes Deployments, Pods, and Services.
- Exposing Kubernetes applications using AWS LoadBalancer.
- Using AWS CLI, kubectl, and eksctl.
- Troubleshooting basic cloud and Kubernetes deployment issues.

## ✅ Project Outcome

Successfully deployed an NGINX web application on Amazon EKS and exposed it to external users through a Kubernetes LoadBalancer Service.

This project helped me understand how AWS infrastructure and Kubernetes work together to deploy and expose containerized applications.

## 👩‍💻 About Me

I am an aspiring DevOps Engineer interested in cloud computing, automation, containerization, and infrastructure management.

This project is part of my hands-on learning journey in AWS and DevOps technologies.

**Thank you for visiting my project!**
