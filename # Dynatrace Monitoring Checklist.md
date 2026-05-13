

# Dynatrace Monitoring Checklist (Nested)

## 1. Préparation et gouvernance
- [ ] Définir les objectifs de monitoring
  - [ ] Cloud
  - [ ] Infra
  - [ ] Apps
  - [ ] SaaS
- [ ] Créer une liste globale à monitorer
  - [ ] Documentation
  - [ ] Partage sur SharePoint
- [ ] Créer un plan de tagging
  - [ ] Applications
  - [ ] Environnements
  - [ ] Équipes
  - [ ] Documentation + SharePoint
- [ ] Définir les Management Zones
  - [ ] Prod
  - [ ] Dev
  - [ ] Test
  - [ ] Documentation + SharePoint

## 2. Monitoring Infrastructure
- [ ] Installer Dynatrace OneAgent
  - [ ] Linux
  - [ ] Windows
- [ ] Activer la surveillance des processus
  - [ ] CPU
  - [ ] Mémoire
  - [ ] I/O
- [ ] Configurer la surveillance réseau
  - [ ] Latence
  - [ ] Throughput
- [ ] Vérifier la couverture des bases de données
  - [ ] SQL
  - [ ] NoSQL
- [ ] Activer la surveillance des logs (Dynatrace Log Monitoring)

## 3. Monitoring Cloud
- [x] Connecter Dynatrace aux fournisseurs Cloud ✅ 2025-09-18
  - [x] Azure (VM, App Services, AKS) ✅ 2025-09-18
  - [ ] GCP (Compute Engine, GKE)
- [x] Activer la collecte des métriques de facturation (FinOps) ✅ 2025-09-18
- [ ] Configurer la surveillance des services managés
  - [ ] S3
  - [ ] Azure Blob
  - [ ] Autres
- [ ] Déployer ActiveGate pour environnements hybrides

## 4. Monitoring Kubernetes & Conteneurs
- [ ] Installer Dynatrace Operator
- [ ] Activer l’auto-injection des OneAgents dans les pods
- [ ] Configurer la surveillance des workloads
  - [ ] CPU
  - [ ] Mémoire
  - [ ] Pods
- [ ] Activer la surveillance
  - [ ] Namespaces
  - [ ] Service mesh (Istio, Linkerd)

## 5. Monitoring Applications
- [x] Activer RUM (Real User Monitoring) ✅ 2025-09-18
- [ ] Configurer Synthetic Monitoring
  - [ ] Tests de disponibilité
  - [ ] Tests de performance
- [ ] Activer la surveillance des transactions distribuées (PurePath)
- [ ] Définir SLOs et SLIs
  - [ ] Latence
  - [ ] Taux d’erreur
- [ ] Ajuster les seuils Apdex par application

## 6. Monitoring SaaS
- [ ] Configurer la surveillance SaaS critiques
  - [ ] Office 365
  - [ ] Salesforce
  - [ ] Autres
- [ ] Déployer synthetics pour tester la disponibilité
- [ ] Intégrer les API SaaS (si disponibles)

## 7. Alerting et Notifications
- [x] Créer des profils d’alerte par environnement ✅ 2025-09-18
- [ ] Configurer les intégrations
  - [ ] Teams
  - [ ] Autres
- [ ] Définir les fenêtres de maintenance

## 8. Dashboards et Reporting
- [ ] Créer des dashboards par domaine
  - [x] Cloud ✅ 2025-09-18
  - [ ] Infra
  - [x] Apps ✅ 2025-09-18
  - [ ] FinOps
- [ ] Mettre en place des rapports automatisés
  - [ ] IT
  - [ ] Finance
- [ ] Activer Davis AI
  - [x] Anomalies ✅ 2025-09-18
  - [ ] Prédictions

## 9. Automatisation et Configuration-as-Code
- [ ] Déployer Monaco (GitOps)
- [ ] Versionner
  - [ ] Auto-tagging
  - [ ] Alertes
  - [ ] Dashboards
- [ ] Automatiser les déploiements via CI/CD

## 10. Documentation
- [ ] Architecture & périmètre de surveillance
  - [ ] Description des environnements couverts
    - [ ] Cloud
    - [ ] On-Prem
    - [ ] Kubernetes
    - [ ] SaaS
  - [ ] Liste des composants monitorés
    - [ ] VM
    - [ ] Conteneurs
    - [ ] Bases de données
    - [ ] Services managés
  - [ ] Schéma d’architecture Dynatrace
- [ ] Configuration & Paramétrage
  - [ ] Management Zones et tagging
  - [ ] Monitoring applicatif (RUM, Synthetic, PurePath)
  - [ ] Seuils d’alertes, profils, intégrations
  - [ ] Extensions / scripts spécifiques (Monaco, API)
- [ ] Gouvernance & Processus
  - [ ] Rôles et responsabilités
  - [ ] Procédures de maintenance
  - [ ] Plan de reporting (dashboards, KPIs FinOps)
  - [ ] Politique de gestion des accès (tokens API, RBAC)
