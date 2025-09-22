# 🚀 Kubernetes Manifests - Déploiement Minikube

## 📋 Vue d'ensemble
Ce repository contient les **manifests Kubernetes** pour déployer une architecture complète d'application web moderne sur **Minikube**.  
Il inclut :  

- **Frontend Angular** avec Service + Ingress  
- **Backend Spring Boot** avec configuration ConfigMap + Secret  
- **Base de données MySQL** avec volume persistant  
- **PhpMyAdmin** pour l'administration  
- **Jenkins CI/CD** avec RBAC, PVC et Dockerfile personnalisé  
- **Ingress Controller** pour le routage multi-domaines  

⚠️ **Note** : Ce repository contient uniquement les fichiers de configuration Kubernetes.

---

## 🏗️ Architecture du Système
![Architecture du Système](images/archi-sys.png)

---

## 📁 Structure du Repository

```
MANIFESTS_MINIKUBE/
├── README.md
├── angular/
│   └── angular-deploy.yaml
├── ingress/
│   └── ingress-deploy.yaml
├── jenkins/
│   ├── Dockerfile
│   ├── jenkins-crb.yaml
│   ├── jenkins-deployment.yaml
│   ├── jenkins-pvc.yaml
│   ├── jenkins-sa.yaml
│   └── Jenkinsfile
├── mysql/
│   ├── mysql-configmap.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-pvc.yaml
│   └── mysql-secret.yaml
├── phpmyadmin/
│   └── phpmyadmin-deploy.yaml
└── spring/
    ├── spring-configmap.yaml
    ├── spring-deployment.yaml
    └── spring-secret.yaml
```

---

## ✅ Prérequis

- **Kubernetes Cluster** : Minikube v1.30+  
- **Ingress Controller** : NGINX ou équivalent  
- **StorageClass** activée pour les PVC  
- **Docker configuré sur Minikube** :  

```bash
eval $(minikube docker-env)
```

⚠️ Cette configuration doit être relancée dans chaque nouveau terminal.

---

## 🛠️ Construction des Images

### Frontend Angular
```bash
cd frontend/
docker build -t angular-app:latest .
```

### Backend Spring Boot
```bash
cd backend/
docker build -t spring:latest .
```

Vérifier les images disponibles dans Minikube :  
```bash
docker images | grep -E "(angular-app|spring)"
```

Dans les manifests (`angular-deploy.yaml`, `spring-deployment.yaml`) :  
```yaml
image: angular-app:latest
image: spring:latest
imagePullPolicy: Never
```

---

## 🚀 Déploiement Manuel

1. **Déployer MySQL**
```bash
kubectl apply -f mysql/mysql-secret.yaml
kubectl apply -f mysql/mysql-configmap.yaml
kubectl apply -f mysql/mysql-pvc.yaml
kubectl apply -f mysql/mysql-deployment.yaml
```

2. **Déployer Spring Boot**
```bash
kubectl apply -f spring/spring-secret.yaml
kubectl apply -f spring/spring-configmap.yaml
kubectl apply -f spring/spring-deployment.yaml
```

3. **Déployer Angular + PhpMyAdmin**
```bash
kubectl apply -f angular/angular-deploy.yaml
kubectl apply -f phpmyadmin/phpmyadmin-deploy.yaml
```

4. **Configurer Ingress**
```bash
kubectl apply -f ingress/ingress-deploy.yaml
```

5. **Vérifier**
```bash
kubectl get pods,svc,ingress
```

---

## 🤖 Déploiement Automatisé (Jenkins CI/CD)

### Étape 1 : Déployer Jenkins
```bash
kubectl apply -f jenkins/jenkins-sa.yaml
kubectl apply -f jenkins/jenkins-crb.yaml
kubectl apply -f jenkins/jenkins-pvc.yaml
kubectl apply -f jenkins/jenkins-deployment.yaml
```

### Étape 2 : Accès Jenkins
- **URL** : `http://<minikube-ip>:30080`  
- Installer les plugins :  
  - Kubernetes Plugin  
  - Docker Pipeline Plugin  
  - Git Plugin  
  - Pipeline Plugin  

### Étape 3 : Jenkinsfile
Un **Jenkinsfile** est inclus dans le dossier `jenkins/` pour automatiser les builds et déploiements.

---

## 📊 Vérification du Déploiement

```bash
kubectl get pods
kubectl get svc,ep
kubectl get ingress -o wide
kubectl get pv,pvc
```

Logs applicatifs :  
```bash
kubectl logs -f deployment/spring-app-deploy
kubectl logs -f deployment/mysql
```

---

## 🌐 Accès aux Services

### DNS Local
Récupérer l’IP Ingress :
```bash
kubectl get ingress
```

Modifier `/etc/hosts` (Linux/Mac) ou `C:\Windows\System32\drivers\etc\hosts` (Windows) :  
```
<INGRESS-IP>  ams-app.com
<INGRESS-IP>  pma.ams-app.com
```

### URLs
- Application : [http://ams-app.com](http://ams-app.com)  
- API Backend : [http://ams-app.com/api](http://ams-app.com/api)  
- PhpMyAdmin : [http://pma.ams-app.com](http://pma.ams-app.com)  
- Jenkins : `http://<node-ip>:30080`

---

## 📌 Bonnes Pratiques
- Utiliser un **registry privé** en production (Harbor, Docker Hub, etc.)  
- Sécuriser les secrets avec **SealedSecrets** ou Vault  
- Monitorer avec **Prometheus + Grafana**  
