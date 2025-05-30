# Cahier des Charges – Plateforme de Streaming Inspirée de Netflix avec Infrastructure DevOps Modernisée

## Introduction

Le monde du streaming vidéo repose sur des infrastructures complexes nécessitant :
- Haute disponibilité
- Livraison continue
- Gestion fluide des versions
- Observabilité robuste

Ce projet explore les meilleures pratiques DevOps modernes à travers une plateforme de streaming locale inspirée de Netflix, intégrant :
- Conteneurisation
- CI/CD
- Infrastructure as Code (IaC)
- GitOps
- Monitoring
- DevSecOps
- Architectures serverless

## Objectifs Pédagogiques

Les apprenants devront :

### Infrastructure
✅ Mettre en place une infrastructure complète pour héberger une plateforme vidéo  
✅ Utiliser Git comme source unique de vérité  
✅ Orchestrer les conteneurs avec Kubernetes  

### Automatisation
✅ Automatiser la livraison avec CI/CD (GitLab/Jenkins)  
✅ Implémenter l'Infrastructure as Code (Terraform)  

### Monitoring & Sécurité
✅ Mettre en œuvre l'observabilité (Prometheus + Grafana)  
✅ Sécuriser les pipelines et l'infrastructure (DevSecOps)  

### Scaling
✅ Gérer le scaling automatique avec Knative (serverless)  

## Architecture de la Solution

### Composants Principaux

| Composant | Technologie | Rôle |
|-----------|-------------|------|
| Frontend | React/Vue.js | Interface utilisateur |
| Backend | Node.js + MongoDB | API REST/GraphQL |
| Stockage | PVC Kubernetes | Stockage vidéo local |
| Versioning | Gitea | Gestion GitOps |
| CI/CD | Jenkins/GitLab CI | Pipelines automatisés |
| Monitoring | Prometheus+Grafana | Observabilité |
| Sécurité | SAST/DAST | Scans et contrôles |
| Serverless | Knative | Microservices à la demande |

## Environnement Technique

- **Cluster Kubernetes** : Minikube avec Ingress + Metrics Server
- **Stockage** : NFS local ou HostPath
- **Git** : Gitea en conteneur Docker
- **CI/CD** : Jenkins pod ou GitLab Runner
- **Monitoring** : Prometheus Operator + Grafana

## Plan de Réalisation – Bootcamp DevOps 3 Mois

### Mois 1 – Conteneurisation & GitOps local
- 🐳 Docker : Création des images
- 🔄 Git + Gitea : Gestion des dépôts
- 🐧 Linux : Scripting et administration
- ☸️ Kubernetes : Pods, Services, Volumes
- 🔧 CI Local : Pipelines Jenkins

### Mois 2 – DevOps Cloud & Infrastructure as Code
- 🏗 Terraform : Ressources cloud
- ⚙️ GitLab CI/Jenkins : Pipelines avancés
- 👀 Supervision : Prometheus/Grafana
- 🔒 DevSecOps : Gestion des secrets

### Mois 3 – Observabilité, sécurité, serverless
- 🚀 ArgoCD : GitOps avancé
- ⚡ Knative : Microservices serverless
- 📊 Logging : Fluentd/Loki
- 🎓 Finalisation : Documentation et soutenance

## Exercice de Soutenance

**Objectif final** :  
Démontrer le déploiement automatisé d'une plateforme complète avec :
- Upload et lecture vidéo
- Monitoring intégré
- Scaling automatique via Knative
- Intégration GitOps + CI/CD

**Bonus** :  
Extension vers un provider cloud avec Terraform si ressources disponibles 🚀