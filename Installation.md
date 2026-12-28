# Installation Guide – AWS EKS NGINX Deployment

This guide explains the complete process of setting up an Amazon EKS cluster, deploying an NGINX application using Kubernetes, and exposing it through an AWS LoadBalancer.

## 1. Prerequisites

Before starting the deployment, ensure the following requirements are available:

- An active AWS account.
- An IAM identity with the necessary permissions to create and manage EC2, EKS, IAM, VPC, and Load Balancing resources.
- An Ubuntu EC2 instance to manage the EKS cluster.
- SSH access to the EC2 instance.
- Basic knowledge of Linux commands and AWS services.

## 2. Launch an Ubuntu EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to the EC2 dashboard.
3. Click **Launch Instance**.
4. Provide an instance name.
5. Select Ubuntu Server as the AMI.
6. Choose an appropriate instance type.
7. Configure the key pair for SSH access.
8. Configure the security group to allow SSH access from your IP address.
9. Launch the instance.

Connect to the instance:

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Update the Ubuntu packages:

```bash
sudo apt update
sudo apt upgrade -y
```

## 3. Install AWS CLI

AWS CLI is used to interact with AWS services from the command line.

```bash
sudo apt install unzip curl -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install
```

Verify the installation:

```bash
aws --version
```

## 4. Configure AWS CLI

Configure AWS credentials:

```bash
aws configure
```

Provide the following details when prompted:

```text
AWS Access Key ID: <YOUR_ACCESS_KEY>
AWS Secret Access Key: <YOUR_SECRET_KEY>
Default region name: <YOUR_AWS_REGION>
Default output format: json
```

Alternatively, an IAM role attached to the EC2 instance can provide AWS permissions without storing access keys.

Verify the AWS identity:

```bash
aws sts get-caller-identity
```

## 5. Install kubectl

kubectl is the Kubernetes command-line tool used to manage cluster resources.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify the installation:

```bash
kubectl version --client
```

## 6. Install eksctl

eksctl is a command-line utility used to create and manage Amazon EKS clusters.

```bash
ARCH=amd64

PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"

tar -xzf eksctl_${PLATFORM}.tar.gz -C /tmp

sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
```

Verify the installation:

```bash
eksctl version
```

## 7. Create an Amazon EKS Cluster

Use eksctl to create the EKS cluster with a managed node group.

Example command:

```bash
eksctl create cluster \
  --name my-cluster \
  --region ap-south-1 \
  --nodegroup-name ng-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2
```

The cluster creation process provisions the required AWS infrastructure, including the EKS control plane, networking resources, and worker nodes.

Cluster creation may take several minutes.

**Note:** Replace the cluster name, AWS region, and instance type with the actual values used in your deployment.

## 8. Configure kubectl for EKS

After the EKS cluster is successfully created, configure kubectl to communicate with the cluster.

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-cluster
```

Verify the cluster connection:

```bash
kubectl get nodes
```

Check the cluster information:

```bash
kubectl cluster-info
```

## 9. Create the Kubernetes Deployment

A Kubernetes Deployment manages the NGINX application and ensures that the desired number of Pods are running.


Create a file named `deployment.yml`.

### deployment.yml

```yml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Apply the Deployment

```bash
kubectl apply -f kubernetes/deployment.yml
```

Verify the Deployment:

```bash
kubectl get deployments
```

Check the Pods:

```bash
kubectl get pods
```

## 10. Create the Kubernetes Service

Create a file named `service.yml`. 

### service.yml

```yml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### Apply the Service

```bash
kubectl apply -f kubernetes/service.yaml
```

Verify the Service:

```bash
kubectl get services
```

Check the Service details:

```bash
kubectl describe service nginx-service
```

## 11. Access the NGINX Application

After creating the LoadBalancer Service, AWS provisions the external load balancer according to the cluster's networking configuration.

Check the external endpoint:

```bash
kubectl get svc nginx-service
```

Wait until an external address is assigned.

Copy the external DNS name and open it in a web browser:

```text
http://<LOADBALANCER-DNS-NAME>
```

The default NGINX welcome page should appear, confirming that the application is accessible through the external endpoint.

## 12. Verify the Deployment

Use the following commands to verify the Kubernetes resources.

**Check cluster nodes:**

```bash
kubectl get nodes
```

**Check deployments:**

```bash
kubectl get deployments
```

**Check Pods:**

```bash
kubectl get pods -o wide
```

**Check Services:**

```bash
kubectl get services
```

**Describe the NGINX Service:**

```bash
kubectl describe service nginx-service
```

**View application logs:**

```bash
kubectl logs -l app=nginx
```

## 13. Clean Up AWS Resources

To avoid unnecessary AWS charges, delete the EKS cluster after completing the project if it is no longer required.

```bash
eksctl delete cluster \
  --name my-cluster \
  --region ap-south-1
```

Wait for the deletion process to finish and verify that the associated resources have been removed.

**Important:** Check for any separately created AWS resources that might still incur charges.

## Conclusion

By following these steps, an NGINX application can be deployed on Amazon EKS and exposed externally through a Kubernetes LoadBalancer Service.

This project provides practical experience with AWS infrastructure, Kubernetes Deployments, Pods, Services, and external application access.
