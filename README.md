# SOFE3980U – Lab 3: Binary Calculator Deployment using Docker and Kubernetes

## Project Description

This project demonstrates how a Spring Boot Binary Calculator web application can be containerized and deployed on a Kubernetes cluster using Google Cloud Platform (GCP). The application was first packaged into a Docker image and uploaded to Google Artifact Registry. The Docker image was then deployed on Google Kubernetes Engine (GKE), where Kubernetes automatically created and managed the application containers.

Initially, the application was deployed using imperative Kubernetes commands (`kubectl create deployment` and `kubectl expose`). As part of the lab requirements, these resources were deleted and recreated using Deployment and Service YAML configuration files. This demonstrates the declarative deployment approach used in modern cloud-native application development.

The project combines application development, containerization, cloud deployment, Kubernetes resource management, and version control into a complete deployment workflow.

---

# Project Objectives

The objectives of this project are to:

- Package a Spring Boot application inside a Docker container.
- Store Docker images in Google Artifact Registry.
- Deploy containerized applications on Google Kubernetes Engine.
- Understand how Kubernetes manages application Pods and Deployments.
- Expose applications externally using Kubernetes LoadBalancer Services.
- Replace imperative deployment commands with reusable YAML configuration files.
- Gain practical experience with cloud-native application deployment.

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Java | Application development |
| Spring Boot | Web framework used to develop the Binary Calculator |
| Apache Maven | Project build and dependency management |
| Docker | Containerization of the application |
| Google Artifact Registry | Storage of Docker images |
| Google Kubernetes Engine (GKE) | Hosting and managing Kubernetes cluster |
| Kubernetes | Deployment and orchestration platform |
| YAML | Declarative configuration of Kubernetes resources |
| Git | Version control |
| GitHub | Source code repository |

---

# Project Structure

```
BinaryCalculatorWebapp
│
├── src/
│   ├── main/
│   └── test/
│
├── target/
│
├── Dockerfile
├── pom.xml
├── binarycalculator-deployment.yaml
├── binarycalculator-service.yaml
└── README.md
```

---

# File Description

## Dockerfile

The Dockerfile contains the instructions required to build a Docker image for the Binary Calculator application. It specifies the Java runtime environment, copies the executable JAR file into the image, exposes port 8080 and defines the command used to start the Spring Boot application.

---

## binarycalculator-deployment.yaml

This YAML file defines the Kubernetes Deployment responsible for managing the Binary Calculator application.

The deployment specifies:

- Deployment name
- Number of replicas
- Pod labels
- Docker image location
- Container name
- Application port

Using a Deployment allows Kubernetes to automatically recreate Pods if they fail and maintain the required number of running instances.

---

## binarycalculator-service.yaml

This YAML file creates a Kubernetes LoadBalancer Service.

Its responsibilities include:

- Selecting the application Pods
- Providing a stable network endpoint
- Exposing the application through an external IP address
- Forwarding client requests to the running application

Without this Service, the application would only be accessible inside the Kubernetes cluster.

---

# Deployment Workflow

The application deployment followed these steps:

### Step 1

Build the Spring Boot application.

```bash
mvn clean package
```

---

### Step 2

Create a Docker image.

```bash
docker build -t us-central1-docker.pkg.dev/project-f02fae18-ddfe-4837-bdd/sofe3980u/binarycalculator:latest .
```

---

### Step 3

Upload the Docker image to Google Artifact Registry.

```bash
docker push us-central1-docker.pkg.dev/project-f02fae18-ddfe-4837-bdd/sofe3980u/binarycalculator:latest
```

---

### Step 4

Deploy the application on Kubernetes.

Initially:

```bash
kubectl create deployment
kubectl expose deployment
```

Later, according to the lab requirements, the Deployment and Service were deleted and recreated using YAML files.

---

### Step 5

Deploy using YAML.

```bash
kubectl apply -f binarycalculator-deployment.yaml
kubectl apply -f binarycalculator-service.yaml
```

---

### Step 6

Verify deployment.

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

---

### Step 7

Access the application.

Once the LoadBalancer Service receives an external IP address, the Binary Calculator can be accessed through a web browser using:

```
http://<External-IP>:8080
```

---

# Key Learning Outcomes

Through this project, the following practical concepts were implemented:

- Building executable Spring Boot applications.
- Creating Docker images from application source code.
- Understanding the relationship between Docker images and containers.
- Uploading images to a cloud container registry.
- Deploying applications to a Kubernetes cluster.
- Managing Pods using Kubernetes Deployments.
- Exposing applications using LoadBalancer Services.
- Creating reusable Deployment and Service YAML files.
- Understanding declarative infrastructure management.
- Using Git and GitHub for project version control.

---

# Repository Contents

This repository includes:

- Binary Calculator Spring Boot source code
- Maven project files
- Dockerfile
- Kubernetes Deployment YAML
- Kubernetes Service YAML
- Project documentation

---

# Author

**Hiranmayee**

Master of Engineering (Software Engineering)

Ontario Tech University
