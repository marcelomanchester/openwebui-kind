# Open Web UI on Kubernetes (Kind) - M1 MacBook Pro

This project sets up a local development environment for Open Web UI using Kubernetes (Kind) on a MacBook Pro M1, with native Ollama integration for GPU-accelerated AI models.

## Architecture

- **Open Web UI**: Containerized and running in Kind cluster
- **Ollama**: Running natively on macOS for GPU acceleration
- **Ingress**: Nginx Ingress Controller exposing the service at `ai.manga.local`
- **Persistence**: PersistentVolumeClaim for chat history and model data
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
brew install ollama
```

### 2. Create Kind Cluster

```bash
# Create the Kind cluster with ARM64 support
kind create cluster --config kind-config.yaml --name openwebui-cluster

# Verify cluster is running
kubectl cluster-info --context kind-openwebui-cluster
```

### 3. Install Nginx Ingress Controller

```bash
# Install Nginx Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait for ingress controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### 4. Start Ollama (Native on macOS)

```bash
# Start Ollama service
ollama serve

# In another terminal, pull some models
ollama pull llama2
ollama pull llama2:13b
ollama pull llama2:70b
```

### 5. Deploy Open Web UI

```bash
# Create the data directory
mkdir -p /Users/marcelomanchester/homelab/volumes/openwebui-kind/data

# Apply Kubernetes manifests
kubectl apply -f k8s/openwebui-pv.yaml
kubectl apply -f k8s/openwebui-deployment.yaml
kubectl apply -f k8s/openwebui-service.yaml
kubectl apply -f k8s/openwebui-ingress.yaml

# Wait for deployment to be ready
kubectl wait --for=condition=available --timeout=300s deployment/openwebui
```

### 6. Configure Local DNS

Add the following line to your `/etc/hosts` file:

```bash
sudo echo "127.0.0.1 ai.manga.local" >> /etc/hosts
```

### 7. Access Open Web UI

Open your browser and navigate to:
- **HTTP**: http://ai.manga.local
- **HTTPS**: https://ai.manga.local (if TLS is configured)

## Configuration Details

### Environment Variables

- `OLLAMA_API_URL`: Points to native Ollama API at `http://host.docker.internal:11434`
- `WEBUI_SECRET_KEY`: Secret key for Open Web UI (change in production)
- `DEFAULT_MODELS`: Pre-configured models available in the UI

### Volume Mounts

- **Persistent Data**: `/app/data` - Stores chat history, user data, and model configurations
- **Host Path**: `/Users/marcelomanchester/homelab/volumes/openwebui-kind/data`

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

1. **Ollama Connection Failed**: Ensure Ollama is running with `ollama serve`
2. **Image Pull Issues**: Verify ARM64 compatibility with `docker manifest inspect openwebui/open-web-ui-ollama:v0.3.27-ollama`
3. **Permission Issues**: Check volume permissions in the host path
4. **DNS Resolution**: Verify `/etc/hosts` entry for `ai.manga.local`

## Development Workflow

1. **Start Ollama**: `ollama serve`
2. **Start Cluster**: `kind start cluster openwebui-cluster`
3. **Deploy**: `kubectl apply -f k8s/`
4. **Access**: http://ai.manga.local
5. **Stop**: `kind stop cluster openwebui-cluster`

## Cleanup

```bash
# Delete the cluster
kind delete cluster --name openwebui-cluster

# Remove from /etc/hosts
sudo sed -i '' '/ai.manga.local/d' /etc/hosts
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
