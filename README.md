#  Project 4: Deploy Prometheus & Grafana on Self-Managed Kubernetes (EC2) using Terraform & Helm

---

##  Overview

This project demonstrates how to deploy a complete monitoring stack on a **self-managed Kubernetes cluster** hosted on AWS EC2 instances.
We use **Terraform** for infrastructure provisioning and **Helm** to deploy **Prometheus** and **Grafana** for monitoring and visualization.

---

##  Objective

* Provision EC2 instances using Terraform
* Set up a self-managed Kubernetes cluster using kubeadm
* Deploy Prometheus for metrics collection
* Deploy Grafana for visualization
* Integrate monitoring stack with Kubernetes

---

##  Architecture Diagram

![Architecture](img/architecture.png)

---

##  Tech Stack

* AWS EC2 (Infrastructure)
* Kubernetes (Self-managed using minikube)
* Terraform (IaC)
* Helm (Package Manager)
* Prometheus (Monitoring)
* Grafana (Visualization)
* kubectl (Cluster Management)

---

## Step 1: EC-2 Instance Setup

Launch an EC-2 insstance with following configurations

1. AMI = Ubuntu
2. Type = t3.medium
3. Security Group = Allow
   * 22 (ssh access)
   * 3000 (Grafana UI)
   * 9090 (Prometheus UI) 
4. Storage = 15 GB

![ec-2](img/EC2-instance.png)

---

## Step 2: Installation

In this Step we will install the tools

### 1. Install Docker 

```
sudo apt update -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker
docker ps
```

### 2. Install Minikube

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start --driver=docker # Starts kubernetes cluster using docker driver
kubectl get nodes
```
Cluster Details:

* Minikube version: v1.38.1
* Kubernetes version: v1.35.1
* Driver: Docker (29.2.1)
* Default namespace: default

![minikube-start](img/minikube-started.png)

### 3. Install Kubectl

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

### 4. Install Terraform
```
wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
unzip terraform_1.6.6_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform -v
```

![terraform](img/terraform-installed.png)


### 5. Install Helm & Add Repositories

```
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

![helm-installled](img/helm-started.png)


---
## Step 3: Terraform Init, Validate & Apply

```
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```
![tf-init](img/terraform-init.png)
![tf-init](img/terraform-plan.png)
![tf-init](img/terraform-apply.png)

---

## Step 4: Verification

###  Verify Pods and Service Created

```
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```
![pods-svc](img/pods%20and%20svc%20verify.png)

---

## Step 5: Access Prometheus

### 1. Port Forwording
```
# Since Minikube runs locally on EC2, port-forwarding is used to expose both Grafana and Prometheus on the EC2 public IP.
kubectl port-forward -n monitoring svc/prometheus-server --address 0.0.0.0 9090:80
```
![prometheus-connect](img/prometheus-connect.png)

### 2. On Browser

Open Browser and enter the ec2-instance's public ip and prometheus port number i.e 9090

![prometheus](img/promtheus-webpage.png)

---

## Step 6: Access Grafana

### 1. Port Forwording
```
kubectl port-forward -n monitoring svc/grafana --address 0.0.0.0 3000:80
```

![grfana-connect](img/grafana-connect.png)

### 2. On Browser

Open Browser and enter the ec2-instance's public ip and prometheus port number i.e 3000

![grafana-webpage](img/grafana-webpage.png)

---

##  Step 7: Configure Prometheus Data Source

* Go to **Settings → Data Sources**
* Add Prometheus
* Use URL:

```
http://prometheus-server.monitoring.svc.cluster.local
```

* Click **Save & Test**

![datasource](img/added-datasource.png)

---

##  Step 8: Import Dashboards

| Dashboard                     | ID   |
| ----------------------------- | ---- |
| Kubernetes Cluster Monitoring | 315  |
| Node Exporter Full            | 1860 |
| Kubernetes Pods               | 6417 |

![dashboard](img/dashboard-1.png)
![dashboard](img/dashboard-2.png)


---

### Step 9: Cleanup (Important)

```bash
terraform destroy
```

---

##  Key Learnings

* Self-managed Kubernetes cluster setup using kubeadm
* Infrastructure provisioning using Terraform
* Application deployment using Helm
* Monitoring Kubernetes using Prometheus
* Visualization using Grafana

---
##  Challenges Faced & Resolutions

| Challenge                                | Description                                                 | Resolution                                                               |
| ---------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| Pods stuck in Pending state | Insufficient CPU/Memory on EC2 instances | Upgraded instance type to t3.medium            |
| Grafana not showing data                 | Prometheus not configured correctly as data source          | Set correct URL: `http://prometheus-server.monitoring.svc.cluster.local` |

---


##  Benefits of This Approach

* Full control over Kubernetes cluster
* Better understanding of cluster internals
* Cost-effective compared to managed services
* Real-world DevOps experience

---



##  Author

**Shantanu Pramod Vedpathak**

*LinkedIn* = www.linkedin.com/in/shantanu-vedpathak-b949562b5

---

##  Conclusion

This project showcases the deployment of a monitoring stack on a self-managed Kubernetes cluster using modern DevOps tools like Terraform and Helm, providing scalable and automated infrastructure with real-time monitoring capabilities.

---
