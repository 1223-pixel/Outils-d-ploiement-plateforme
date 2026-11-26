# Outils de déploiement de plateformes (IaC & DevSecOps)

**Enseignante :** Dr. Nadia FETTAH  
**Établissement :** INSA Centre Val de Loire  
**Formation :** STI 4A  
**Année universitaire :** 2026/2027

---

## 🎯 Objectif du cours

Ce cours présente l'**Infrastructure as Code (IaC)**, c'est-à-dire la création et la gestion
d'environnements informatiques à partir de code. Les étudiants apprennent à :
- virtualiser et conteneuriser des applications ;
- configurer automatiquement des serveurs avec Ansible ;
- intégrer la sécurité tout au long du cycle de développement (approche DevSecOps).

---

## 📚 Programme

### 1. Virtualisation, Docker et Vagrant
- Distinguer machine virtuelle et conteneur, et choisir la solution adaptée
- Construire une image avec un Dockerfile et gérer le cycle de vie d'un conteneur
- Décrire une application multi-conteneurs avec Docker Compose
- Limiter, superviser et mettre à l'échelle les ressources (CPU, mémoire)
- Créer des environnements reproductibles avec un Vagrantfile

### 2. Ansible
- Structurer un inventaire (groupes, variables, inventaire dynamique)
- Écrire des playbooks idempotents avec les modules adaptés
- Utiliser variables, facts, templates Jinja2, handlers, conditions et boucles
- Organiser le code en rôles réutilisables
- Protéger les secrets avec Ansible Vault et gérer les erreurs

### 3. DevSecOps
- Expliquer les principes DevSecOps et le « shift left »
- Concevoir un pipeline CI/CD intégrant des contrôles de sécurité
- Situer et utiliser SAST, DAST et SCA dans le cycle de développement
- Externaliser et protéger les secrets applicatifs
- Sécuriser les images Docker et un cluster Kubernetes (RBAC, politiques réseau)

---

## 🚀 Projets proposés

Les projets valident le module. Chaque équipe choisit **un** sujet et doit automatiser
le déploiement de bout en bout dans une logique **DevSecOps**.

### Projet 1 — Plateforme PaaS de « Workers »
Prototype de PaaS qui gère dynamiquement un parc de machines (Workers) et les loue
à des clients pour une durée déterminée.
- Les Workers s'enregistrent d'eux-mêmes auprès du serveur (infrastructure opportuniste)
- Continuité de service en cas de panne matérielle
- **Outils :** Docker, Ansible, Vagrant

### Projet 2 — Plateforme de conteneurs isolés pour le pentesting
Plateforme qui fournit à chaque utilisateur un environnement isolé d'analyse de sécurité.
- Isolation stricte : 1 utilisateur = 1 conteneur
- Provisionnement, surveillance et réparation automatiques des conteneurs
- **Outils :** Vagrant, Ansible, Docker, Docker Compose, Flask, PostgreSQL, Traefik

### Projet 3 — Location d'instances avec accès SSH
Application web qui permet de louer des conteneurs Docker (plusieurs distributions Linux)
pour une durée choisie, avec un accès SSH.
- Inscription / connexion et tableau de bord utilisateur
- Haute disponibilité et résilience
- **Tâches :** API web (Flask), playbooks Ansible, base de données (comptes, locations),
  déploiement des VM et conteneurs (Docker Compose)

---

## 📁 Organisation du dépôt

```
IaC-DevSecOps/
├── Cours/
├── TD-TP/
│   ├── 1-Docker-Vagrant/
│   ├── 2-Ansible/
│   └── 3-DevSecOps/
└── Projets/
    ├── Projet1-PaaS-Workers/
    ├── Projet2-Pentest-Conteneurs/
    └── Projet3-Location-SSH/


---

## 🛠️ Prérequis

- Bases de Linux et de la ligne de commande
- Logiciels à installer : VirtualBox, Vagrant, Docker, Ansible, Git
