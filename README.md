# Open Web UI on Kubernetes (Kind) - M1 MacBook Pro

This project sets up a local development environment for Open Web UI using Kubernetes (Kind) on a MacBook Pro M1, with native Ollama integration for GPU-accelerated AI models.

## Architecture

- **Open Web UI**: Containerized and running in Kind cluster
- **Ollama**: Running natively on macOS for GPU acceleration
- **Ingress**: Nginx Ingress Controller exposing the service at `ai.manga.local`
- **Persistence**: HostPath volumes for chat history and model data
- **Architecture**: ARM64 optimized for M1 MacBook Pro

## Prerequisites

1. **Docker Desktop** with Kind support
2. **Kind** (Kubernetes in Docker)
3. **kubectl** command-line tool
4. **Ollama** installed natively on macOS
5. **Nginx Ingress Controller**

## Setup Instructions

### 1. Install Prerequisites

```bash
# Install Kind
brew install kind

# Install kubectl
brew install kubectl

# Install Ollama
Download Ollama from the official website: https://ollama.ai/download
Drag and drop the downloaded .dmg file to your Applications folder
```

### 2. Create Kind Cluster

```bash
# Create the Kind cluster with ARM64 support
kind create cluster --config kind-config.yaml --name openwebui

# Verify cluster is running
kubectl cluster-info --context kind-openwebui
```

### 3. Install Nginx Ingress Controller

```bash
# Install Nginx Ingress Controller
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml

# Wait for ingress controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### 4. Start Ollama (Native on macOS)

```bash
# Open Ollama from Applications folder
# In another terminal, pull some models
ollama pull llama3.2
```

### 5. Deploy Open Web UI

```bash

# Apply Kubernetes manifests
kubectl apply -f k8s/openwebui-namespace.yaml
kubectl apply -f k8s/
# Wait for deployment to be ready
kubectl wait --for=condition=available --timeout=300s deployment/openwebui -n openwebui-system
```

### 6. Configure Local DNS

Add the following line to your `/etc/hosts` file:

```bash
sudo echo "127.0.0.1 ai.manga.local" >> /etc/hosts
```

### 7. Access Open Web UI

Open your browser and navigate to:
- **HTTP**: http://ai.manga.local

## Configuration Details

### Environment Variables

- `OLLAMA_API_URL`: Points to native Ollama API at `http://host.docker.internal:11434`

### Volume Mounts

- **Persistent Data**: `/app/backend/data` - Stores chat history, user data, and model configurations
- **Host Path**: `./chat-storage`

### Network Configuration

- **Service**: ClusterIP on port 7860
- **Ingress**: Nginx Ingress Controller
- **External Access**: Port 80/443 mapped to host

## Troubleshooting

### Check Pod Status
```bash
kubectl get pods -l app=openwebui
kubectl logs -l app=openwebui
```

### Check Service
```bash
kubectl get svc openwebui
kubectl describe svc openwebui
```

### Check Ingress
```bash
kubectl get ingress
kubectl describe ingress openwebui-ingress
```

### Verify Ollama Connection
```bash
# Test Ollama API from within the cluster
kubectl exec -it deployment/openwebui -- curl http://host.docker.internal:11434/api/tags
```

### Common Issues

1. **Ollama Connection Failed**: Ensure Ollama is running from Applications folder
2. **Image Pull Issues**: Verify ARM64 compatibility with `docker manifest inspect openwebui/open-web-ui-ollama:v0.3.27-ollama`
3. **Permission Issues**: Check volume permissions in the host path
4. **DNS Resolution**: Verify `/etc/hosts` entry for `ai.manga.local`

## Development Workflow

1. **Start Ollama**: Open Ollama from Applications folder
2. **Start Cluster**: `kind start cluster openwebui`
3. **Deploy**: `kubectl apply -f k8s/`
4. **Access**: http://ai.manga.local
5. **Stop**: `kind stop cluster openwebui`

## Cleanup

```bash
# Delete the cluster
kind delete cluster --name openwebui-cluster

# Remove from /etc/hosts
sudo sed -i '' '/ai.manga.local/d' /etc/hosts

# Clean up chat storage (optional)
rm -rf ./chat-storage/*
```

## Performance Tips for M1

1. **Use Native Ollama**: Leverages Metal Performance Shaders for GPU acceleration
2. **Optimize Resource Limits**: Monitor CPU/memory usage with `kubectl top pods`
3. **SSD Storage**: Ensure the host path is on SSD for better I/O performance
4. **Docker Desktop Resources**: Allocate sufficient CPU/memory to Docker Desktop

## Security Notes

- Change `WEBUI_SECRET_KEY` in production
- Consider using TLS certificates for HTTPS
- Restrict network access as needed
- Regularly update images and dependencies
