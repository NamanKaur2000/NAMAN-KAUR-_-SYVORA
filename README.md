# NAMAN-KAUR-_-SYVORA
Assignment based on DevOps including the Kuberneted bonus . 
# 🚀 My Node API

A simple Node.js + Express REST API with CI/CD, Docker, Kubernetes, and Helm integration.  
This project demonstrates modern DevOps workflows for deploying microservices.

---

## 📂 Project Structure
my-node-api/
├─ .github/workflows/ci-cd.yml # GitHub Actions CI/CD pipeline
├─ Dockerfile # Docker image definition
├─ docker-compose.yml # Local container setup
├─ helm-chart/ # Helm chart for Kubernetes
│ ├─ Chart.yaml
│ ├─ values.yaml
│ └─ templates/
│ ├─ deployment.yaml
│ ├─ service.yaml
│ └─ hpa.yaml
├─ k8s/ # Raw Kubernetes manifests
│ ├─ deployment.yaml
│ └─ service.yaml
├─ src/ # Application code
│ ├─ index.js
│ ├─ routes/hello.js
│ └─ package.json
├─ tests/ # Unit tests (Jest + Supertest)
│ └─ unit.test.js
└─ README.md





---

## ⚙️ Requirements
- [Node.js](https://nodejs.org/) >= 18
- npm >= 8
- [Docker](https://www.docker.com/)
- [Kubernetes](https://kubernetes.io/) (Minikube or cloud cluster)
- [Helm](https://helm.sh/) >= 3

---

## 🖥️ Run Locally

```bash
cd src
npm install
npm start

## 🖥️ Run Tests
cd src 
npm test

## Building Docker Image

docker build -t my-node-api .


## Run Container

docker run -p 3000:3000 my-node-api


## Using Docker-Compose

docker-compose up --build


## Deploy To Kubernetes

## Apply Manifests

kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml


## Check Pods 

kubectl get pods


## ⎈ Deploy with Helm
## Install Release

helm install my-node-api ./helm-chart


## Upgrade Release
helm uninstall my-node-api










