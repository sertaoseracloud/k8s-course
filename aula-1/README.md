# Hello World com Minikube e NGINX

Este repositório contém um exemplo **simples** de aplicação estática rodando no Kubernetes usando o **Minikube**.

---

## 🔹 1. Instalação do Minikube

### Pré-requisitos
- Virtualização habilitada (Intel VT-x ou AMD-V).
- Um driver de VM/containers instalado:
  - [Docker](https://docs.docker.com/get-docker/) (recomendado).
  - Ou VirtualBox / Hyper-V / KVM.

### Linux
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
````

### macOS (Intel ou Apple Silicon)

Via Homebrew:

```bash
brew install minikube
```

Manual:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-arm64 # Apple Silicon (M1/M2)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64 # Intel
sudo install minikube-darwin-* /usr/local/bin/minikube
```

### Windows

Com **chocolatey**:

```powershell
choco install minikube
```

Com **winget**:

```powershell
winget install Kubernetes.minikube
```

### Verificar instalação

```bash
minikube version
```

---

## 🔹 2. Subir o cluster

Com Docker (recomendado):

```bash
minikube start --driver=docker
```

Com VirtualBox:

```bash
minikube start --driver=virtualbox
```

Teste:

```bash
kubectl get nodes
```

Saída esperada:

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   30s   v1.30.0
```

---

## 🔹 3. Estrutura do projeto

```
hello-minikube/
├── index.html
├── Dockerfile
├── deployment.yaml
└── service.yaml
```

### `index.html`

```html
<!doctype html>
<html>
  <head><meta charset="utf-8"><title>Hello Minikube</title></head>
  <body><h1>Olá Minikube 🚀 (com NGINX)</h1></body>
</html>
```

### `Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

### `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-web
  template:
    metadata:
      labels:
        app: hello-web
    spec:
      containers:
      - name: nginx
        image: hello-static:1.0
        ports:
        - containerPort: 80
```

### `service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-web
spec:
  selector:
    app: hello-web
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

---

## 🔹 4. Executar aplicação

### Construir a imagem dentro do Minikube

```bash
eval $(minikube docker-env)
docker build -t hello-static:1.0 .
```

### Aplicar manifests

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Acessar a aplicação

Forma 1 (mais simples):

```bash
minikube service hello-web
```

Forma 2 (usando IP + porta):

```bash
minikube ip
# Exemplo: 192.168.49.2
# Abra: http://192.168.49.2:30080
```

---

## 🔹 5. Encerrar

```bash
minikube stop
minikube delete
```

---

## ✅ Resultado

Você verá no navegador:

```
Olá Minikube 🚀 
```
