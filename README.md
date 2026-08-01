# Kubernetes Tutorial Project Flow

## 1. How to Incorporate Kubernetes in a CI/CD Workflow

In your GitHub Actions + AWS project, Kubernetes can replace or complement the deployment process. Here's how:

### Current Workflow Recap

* On pushing to the `main` branch, GitHub Actions builds the latest Docker image, pushes it to Amazon Elastic Container Registry (ECR), and deploys it on an EC2 server.

### Modified Workflow with Kubernetes

#### 1. Push Docker Image to ECR (Same as Before)

GitHub Actions still builds and pushes the Docker image to Amazon ECR.

#### 2. Deploy to Kubernetes

Instead of deploying the image directly on an EC2 instance, deploy it to a Kubernetes cluster running on **AWS EKS** (or another managed Kubernetes service).

Add a deployment step in the GitHub Actions workflow:

```yaml
- name: Deploy to Kubernetes
  run: |
    kubectl apply -f deployment.yaml
```

#### 3. Advantages

* Automatic Scaling
* Fault Tolerance
* Rolling Updates (Zero Downtime Deployment)

#### GitHub Actions Example Workflow

```yaml
name: CI/CD Pipeline with Kubernetes

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Log in to ECR
        run: aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com

      - name: Build and Push Docker Image
        run: |
          docker build -t <image-name>:latest .
          docker tag <image-name>:latest <account-id>.dkr.ecr.<region>.amazonaws.com/<image-name>:latest
          docker push <account-id>.dkr.ecr.<region>.amazonaws.com/<image-name>:latest

      - name: Deploy to Kubernetes
        uses: azure/k8s-deploy@v4
        with:
          manifests: |
            deployment.yaml
            service.yaml
```

This approach integrates Kubernetes seamlessly into your CI/CD workflow.

---

# 2. Where Do People Create Kubernetes Clusters in Real Life?

In real-world deployments, clusters are typically created on **cloud platforms** or **on-premise servers**, depending on organizational requirements.

## On-Premise Clusters

### When Used

* Banks
* Government organizations
* Companies with strict compliance requirements

### How

* kubeadm
* Rancher

### Challenges

* Manual control plane management
* Manual networking
* Manual upgrades
* Infrastructure maintenance

---

## Cloud-Based Clusters

### When Used

Most organizations prefer cloud-managed Kubernetes because it reduces operational overhead.

### Managed Services

* Amazon EKS
* Azure AKS
* Google GKE

### Benefits

* Managed control plane
* Easy scaling
* Cloud integrations
* High availability
* Less maintenance

---

## Why Minikube Is Not Used in Production

Minikube is designed only for local development and testing.

Production environments require:

* High availability
* Auto scaling
* Monitoring
* Security
* Multiple worker nodes

Therefore companies use:

* Amazon EKS
* Azure AKS
* Google GKE
* kubeadm (Self-hosted Kubernetes)

---

# 3. How Do Managed Kubernetes Services (EKS/AKS/GKE) Help?

Managed Kubernetes services simplify Kubernetes by managing the complex infrastructure.

## Features

### 1. Cluster Management

The cloud provider manages:

* Control Plane
* API Server
* Scheduler
* etcd

---

### 2. Networking

The provider automatically configures:

* VPC
* Subnets
* Load Balancers
* Network Policies

---

### 3. Integration with Cloud Services

#### AWS EKS

* IAM
* CloudWatch
* Elastic Load Balancer

#### Azure AKS

* Azure Monitor
* Azure Active Directory

#### Google GKE

* Cloud Monitoring
* Cloud Logging

---

### 4. Scaling

Supports

* Horizontal Scaling
* Vertical Scaling
* Cluster Autoscaler

---

### 5. Easy Upgrades

Managed services allow Kubernetes version upgrades with minimal downtime.

---

### 6. High Availability

The control plane is automatically replicated across multiple Availability Zones.

---

# Comparison of Managed Kubernetes Services

| Feature     | AWS EKS                 | Azure AKS          | Google GKE           |
| ----------- | ----------------------- | ------------------ | -------------------- |
| Ease of Use | Medium                  | Beginner Friendly  | Beginner Friendly    |
| Best For    | Enterprise Applications | Azure Ecosystem    | AI/ML Workloads      |
| Pricing     | Control Plane Charged   | Free Control Plane | Free Control Plane   |
| Advantage   | AWS Integration         | Azure AD           | Advanced Autoscaling |

---

# Managed Kubernetes Services Overview

Managing Kubernetes manually requires maintaining clusters, networking, upgrades, and scaling.

Managed Kubernetes services reduce this operational burden.

Cloud Providers

* AWS → Elastic Kubernetes Service (EKS)
* Azure → Azure Kubernetes Service (AKS)
* Google → Google Kubernetes Engine (GKE)

---

# AWS Elastic Kubernetes Service (EKS)

## What It Feels Like

AWS manages the Kubernetes control plane.

You only manage worker nodes.

---

## Key Features

### AWS Ecosystem Integration

Works seamlessly with

* CloudWatch
* IAM
* Elastic Load Balancer
* Amazon VPC

---

### High Availability

Control plane runs across multiple Availability Zones.

Supports Auto Scaling Groups.

---

### Custom Networking

Supports VPC CNI Plugin.

---

## Why Use It?

Perfect for teams already using AWS.

Supports enterprise-scale applications.

---

# Azure Kubernetes Service (AKS)

## What It Feels Like

One of the easiest Kubernetes services to learn.

Automates

* Cluster creation
* Upgrades
* Security patches

---

## Key Features

### Azure Integration

Works with

* Azure Monitor
* Azure Active Directory
* Azure Blob Storage

---

### Virtual Nodes

Supports Azure Container Instances for serverless workloads.

---

### Simplified Upgrades

Automatic Kubernetes upgrades.

---

## Why Use It?

Best for organizations using Microsoft technologies.

---

# Google Kubernetes Engine (GKE)

## What It Feels Like

Built by Google, creators of Kubernetes.

Offers cutting-edge Kubernetes features.

---

## Key Features

### Smart Cluster Management

Supports

* Autopilot
* Node Pools
* Cluster Autoscaling

---

### AI/ML Optimized

Supports

* Vertex AI
* GPUs
* TPUs

---

### Reliability

* Multi-zone clusters
* Regional clusters
* Pod Autoscaling

---

### Monitoring

Integrated with

* Cloud Logging
* Cloud Monitoring

---

## Why Use It?

Excellent for AI/ML workloads.

---

# Comparison

| Feature     | AWS EKS             | Azure AKS         | Google GKE     |
| ----------- | ------------------- | ----------------- | -------------- |
| Ease of Use | Advanced            | Beginner Friendly | Polished       |
| Integration | AWS Services        | Azure Services    | GCP Services   |
| Autoscaling | Auto Scaling Groups | Simplified        | Advanced       |
| AI/ML       | SageMaker           | Moderate          | Vertex AI      |
| Networking  | Flexible            | Easy              | Seamless       |
| Cost        | Slightly Higher     | Competitive       | Cost Effective |

---

# Real-Life Analogy

## AWS EKS

Like renting a fully featured car where you configure everything yourself.

---

## Azure AKS

Like renting an automatic car that's easy to drive.

---

## Google GKE

Like renting a self-driving car where most operations are handled automatically.

---

# Key Takeaway

Managed Kubernetes services simplify cluster management while providing scalability, security, reliability, and cloud integration.

Choose:

* **AWS EKS** → AWS ecosystem
* **Azure AKS** → Microsoft ecosystem
* **Google GKE** → AI/ML and Google Cloud

---

# Kubernetes Tutorial Project Flow

## Prerequisites

1. Docker Desktop installed and running.
2. Login to Docker Hub.
3. Install Minikube.

---

# Steps to Execute the Project

## 1. Build the Application

* Create or use an existing application.
* Test it locally.

---

## 2. Prepare and Build Docker Image

Create a Dockerfile.

Build the image:

```bash
docker build -t kubernetes-test-app:latest .
```

Verify images:

```bash
docker images
```

Run locally:

```bash
docker run -p 5000:5000 kubernetes-test-app:latest
```

---

## 3. Create Deployment YAML

Create

```
deployment.yaml
```

---

## 4. Install Minikube

Download Minikube from the official installation page.

Start Minikube

```bash
minikube start

# or

minikube start --embed-certs
```

---

# 5. Troubleshooting Minikube

## Common Error

```text
Failing to connect to https://registry.k8s.io/ from both inside the minikube container and host machine

To pull new external images, you may need to configure a proxy.
```

## Solutions

Configure Proxy

```bash
minikube start --docker-env HTTP_PROXY=http://your-proxy:port --docker-env HTTPS_PROXY=https://your-proxy:port
```

Remove Proxy

```bash
unset HTTP_PROXY
unset HTTPS_PROXY
unset NO_PROXY
```

Check Connectivity

```bash
nslookup registry.k8s.io
```

Restart Minikube

```bash
minikube stop
minikube delete --all
```

---

# 6. Verify Cluster

```bash
minikube status
```

```bash
kubectl get all -A
```

```bash
kubectl get pods -A
```

```bash
kubectl get nodes -A
```

---

# 7. Add Nodes

```bash
minikube start --nodes=2
```

or

```bash
minikube start --nodes=2 --embed-certs
```

---

# 8. Load Docker Image

Check images

```bash
minikube image list
```

```bash
docker images
```

Load image

```bash
minikube image load kubernetes-test-app:latest
```

---

# 9. Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

Delete Deployment

```bash
kubectl delete deployment kubernetes-test-app
```

---

# 10. Test Application

Check resources

```bash
kubectl get pods -A
```

```bash
kubectl get nodes -A
```

Delete Pod

```bash
kubectl delete pod <pod-name>
```

Access Service

```bash
minikube service kubernetes-test-app
```

Open Dashboard

```bash
minikube dashboard
```

---

# 11. Debugging

View logs

```bash
kubectl logs -f <pod-id>
```

View services

```bash
kubectl get endpoints
```

```bash
kubectl get service
```

---

# 12. Load Testing

Use Postman

* Collection
* Runs
* Performance
* Run Performance Test

Example

* 10 Users
* 1 Minute

---

# 13. Stop Minikube

```bash
minikube stop
```

---

# 14. Handling ImagePullBackOff

Tag Docker Image

```bash
docker tag kubernetes-test-app:latest <your-dockerhub-username>/kubernetes-test-app:latest
```

Push Image

```bash
docker push <your-dockerhub-username>/kubernetes-test-app:latest
```
