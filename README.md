📘 Student Management System – DevOps CI/CD Project

A backend Student Management System built with Spring Boot and deployed using a complete DevOps pipeline involving Jenkins, Docker, and Kubernetes (Minikube).

This project demonstrates real-world CI/CD practices, containerization, and Kubernetes deployment for a Java backend application.

🚀 Tech Stack

Backend

Java 17

Spring Boot

Maven

DevOps & Cloud

Git & GitHub

Jenkins (CI)

Docker

Kubernetes (Minikube)

📌 Project Overview

The main goal of this project is to understand and implement a complete DevOps workflow starting from source code to containerized deployment on Kubernetes.

The application exposes a simple REST endpoint to validate successful deployment and service accessibility.

🛠️ Features Implemented

Spring Boot backend application

REST API endpoint for health check

Jenkins CI pipeline for automated builds

Docker image creation for the backend

Kubernetes Deployment for container orchestration

Kubernetes Service (NodePort) for external access

Pod scaling to demonstrate high availability

studentmgmt/
│
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── devops/
│                   └── studentmgmt/
│                       ├── StudentmgmtApplication.java
│                       ├── controller/
│                       │   └── HomeController.java
│                       ├── model/
│                       └── service/
│
├── Dockerfile
├── pom.xml
├── deployment.yaml
├── service.yaml
└── README.md


🔗 Application Endpoint

Once deployed, the application exposes the following endpoint:

GET /


Response:

Student Management System Backend is running successfully 🚀

⚙️ CI Pipeline (Jenkins)

The Jenkins pipeline performs the following steps:

Clones the GitHub repository

Builds the project using Maven

Generates a deployable JAR artifact

Archives the build artifact

Docker and Kubernetes steps are handled separately to follow proper CI/CD best practices.

🐳 Docker Setup

The backend is containerized using Docker.

Build Docker Image
docker build -t studentmgmt-backend:1.0 .

Run Container
docker run -d -p 8080:8080 studentmgmt-backend:1.0

☸️ Kubernetes Deployment (Minikube)
Start Minikube
minikube start

Build Image Inside Minikube
& minikube -p minikube docker-env --shell powershell | Invoke-Expression
docker build -t studentmgmt-backend:1.0 .

Deploy Application
kubectl apply -f deployment.yaml

Expose Service
kubectl apply -f service.yaml

Access Application
minikube service studentmgmt-service

📈 Scaling the Application

The application can be scaled easily using Kubernetes:

kubectl scale deployment studentmgmt-deployment --replicas=3


This demonstrates Kubernetes’ ability to manage multiple replicas and load balancing.

🧠 Key Learnings

Difference between CI and CD

Jenkins pipeline configuration

Docker image lifecycle

Kubernetes Deployment and Service concepts

Pod scaling and fault tolerance

Debugging real-world CI/CD and container issues

📌 Future Enhancements

Add frontend (React) and deploy on Kubernetes

Use Kubernetes Ingress instead of NodePort

Automate Docker build and Kubernetes deployment via Jenkins

Deploy on a cloud platform (AWS / GCP)

👨‍💻 Author

Aditya Vichare
Aspiring Backend & DevOps Engineer

⭐ Acknowledgements

This project was built as a hands-on learning exercise to understand real DevOps workflows rather than just theoretical concepts.
