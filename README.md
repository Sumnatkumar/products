"# products" 
1️⃣ What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform.

👉 In simple words:
Kubernetes manages, runs, scales, and heals your application containers automatically.

Why Kubernetes is used?

Deploy applications automatically

Scale applications up/down

Restart failed applications

Load balance traffic

Roll out updates with zero downtime

🔹 Example:
If your Spring Boot app crashes, Kubernetes automatically restarts it.

2️⃣ Is Kubernetes a Product?

❌ No, Kubernetes is NOT a product
✅ It is a platform / framework

Products built on Kubernetes:

Amazon EKS

Google GKE

Azure AKS

OpenShift

These are managed Kubernetes services.

3️⃣ What is a Node in Kubernetes?

A Node is a machine (VM or Physical Server) where your application actually runs.

Types of Nodes:
Type	Description
Master Node	Controls Kubernetes cluster
Worker Node	Runs application containers
4️⃣ Worker Node – Internal Components

Each Worker Node has:

kubelet → talks to Kubernetes

Container Runtime (Docker / containerd)

kube-proxy → networking

📦 Your Spring Boot app runs on Worker Nodes

5️⃣ What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers

Usually 1 Spring Boot app = 1 Pod

📌 Example:

Pod
 └── Spring Boot container

6️⃣ How Java Spring Boot Works in Kubernetes
Step-by-Step Flow:
1️⃣ Build Spring Boot App
mvn clean package

2️⃣ Create Docker Image
FROM openjdk:17
COPY target/app.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]

3️⃣ Push Image to Registry

Docker Hub / AWS ECR / Azure ACR

4️⃣ Deploy to Kubernetes
apiVersion: apps/v1
kind: Deployment
metadata:
  name: springboot-app
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: sumant/springboot-app


👉 Kubernetes creates:

3 Pods

Each pod runs Spring Boot app

Pods distributed across Nodes


7️⃣ Why Spring Boot + Kubernetes is Powerful
Feature	Benefit
Auto-Scaling	Handle high traffic
Self-Healing	Restart crashed apps
Load Balancing	Distribute traffic
Rolling Updates	Zero downtime deployment
Cloud Ready	AWS / Azure / GCP
8️⃣ Real-World Example

🧠 Employee Management System (Spring Boot)

Backend → Spring Boot REST API

Database → MySQL

Kubernetes:

3 pods of backend

1 MySQL pod

Auto-scaling when users increase

9️⃣ Interview One-Line Answers

Q: What is Kubernetes?
➡ A container orchestration platform for managing containerized applications.

Q: What is a Node?
➡ A machine where Kubernetes runs application pods.

Q: How does Spring Boot run in Kubernetes?
➡ Spring Boot runs inside a Docker container, deployed as Pods on Kubernetes nodes.

🔟 Want Next?

I can explain:

Kubernetes Architecture diagram

Deployment vs Pod vs Service

Spring Boot + Kubernetes interview Q&A

Minikube + Spring Boot live example
