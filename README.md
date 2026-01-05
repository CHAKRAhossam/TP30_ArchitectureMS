# TP30 - Istio Service Mesh

## 📋 Description

Service mesh implementation with Istio for traffic management, security, and observability. Demonstrates sidecar proxy pattern with Envoy.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Istio | Service Mesh |
| Envoy | Sidecar Proxy |
| Kubernetes | Container Orchestration |
| Kiali | Service Graph |
| Jaeger | Distributed Tracing |

## 📁 Project Structure

```
TP30-Microservices/
├── car/                   # Car microservice
│   ├── controllers/
│   ├── services/
│   └── istio/
│       ├── virtual-service.yaml
│       └── destination-rule.yaml
├── client/                # Client microservice
├── gateway/
└── README.md
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP30_ArchitectureMS.git
cd TP30_ArchitectureMS

# Install Istio
istioctl install --set profile=demo

# Enable injection
kubectl label namespace default istio-injection=enabled

# Deploy services
kubectl apply -f k8s/
```

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="922" height="459" alt="image" src="https://github.com/user-attachments/assets/3cd9f783-3d51-450c-b04c-be046a05073e" />
<img width="1613" height="340" alt="image" src="https://github.com/user-attachments/assets/0249a242-cd08-4653-bb7e-5aa0ae18ab6a" />
<img width="923" height="459" alt="image" src="https://github.com/user-attachments/assets/ef95114b-9c9d-4511-98db-6625ddbeca8c" />
<img width="963" height="315" alt="image" src="https://github.com/user-attachments/assets/5e0b1764-4a99-42a1-957f-b3f8d4ba98c6" />
