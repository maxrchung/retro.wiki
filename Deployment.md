```bash
# Install Docker Desktop with Kubernetes
# Install Helm

# Build Docker image. Note that `.dockerignore` ignores the `.git` files to reduce space.
docker build -t maxrchung/maxrchung-rails .

# Push image to DockerHub
docker login
docker push maxrchung/retro

# Get Kubernetes contexts
kubectl config get-contexts

# Use local Kubernetes context
kubectl config use-context docker-desktop

# Install ingress controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress ingress-nginx/ingress-nginx

# Check that ingress is running
POD_NAME=$(kubectl get pods -l app.kubernetes.io/name=ingress-nginx -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD_NAME -- /nginx-ingress-controller --version

# Local Helm deploy
cd helm
helm install retro ./frontend --set local=true --set hostPath="/Users/maxchung/retro"
helm uninstall maxrchung-retro

# Shell into local node to troubleshoot host path
docker run -it --rm --privileged --pid=host justincormack/nsenter1
cd "/run/desktop/mnt/host/c/Users/Wax Chug da Gwad/Desktop/maxrchung_rails"

# Production Helm deploy
cd helm
helm install maxrchung-rails . --set railsEnv=production --set local=false
helm upgrade maxrchung-rails . --set railsEnv=production --set local=false
helm uninstall maxrchung-rails
```