# Deploy de Aplicação Fullstack no Kubernetes

## Integrantes da Equipe
- Maria Carlyni

## Objetivo
Realizar o deploy completo de uma aplicação fullstack (React + Flask + PostgreSQL) em um cluster Kubernetes (Kind), garantindo alta disponibilidade, separação por namespaces, configuração via ConfigMap e Secrets, persistência de dados com PVC e exposição externa via NGINX Ingress Controller.

## Arquitetura
- **Namespace `database`**:
  - `StatefulSet` (`postgres`) rodando `postgres:15` conectado a um `PersistentVolumeClaim` (`postgres-pvc` de 1Gi).
  - `Secret` (`postgres-secret`) com `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`.
  - `Service` (`postgres-service`, tipo `ClusterIP` na porta `5432`).
- **Namespace `app`**:
  - **Backend (Flask)**: `Deployment` com 2 réplicas, `Service` (`ClusterIP` porta `5000`), `ConfigMap` (`backend-config` com `DB_HOST=postgres-service.database.svc.cluster.local`), `Secret` (`backend-secret`) e probes (`readinessProbe`/`livenessProbe`) em `/api/health`.
  - **Frontend (React + Nginx)**: `Deployment` com 2 réplicas, `Service` (`ClusterIP` porta `80`) e probes em `/`.
  - **Ingress (`app-ingress`, classe `nginx`)**: encaminha `/` para `frontend-service:80` e `/api` para `backend-service:5000`.

## Imagens no Docker Hub
- Backend: `mariacarlyni/kube-backend:1.0`
- Frontend: `mariacarlyni/kube-frontend:1.0`

## Passo a Passo para Execução

1. Criar o cluster Kind com mapeamento das portas 80 e 443:
```bash
kind create cluster --name projeto-k8s --config kind-config.yaml
```

2. Instalar o NGINX Ingress Controller para Kind:
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
```

3. Aplicar os manifestos Kubernetes:
```bash
kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

4. Verificar os recursos:
```bash
kubectl get all -n database
kubectl get pvc -n database
kubectl get all -n app
kubectl get ingress -n app
```

## Acesso Esperado via Ingress
- Aplicação (Frontend): `http://localhost/`
- API Healthcheck: `http://localhost/api/health`
- API Mensagens: `http://localhost/api/mensagens`


## Evidências

