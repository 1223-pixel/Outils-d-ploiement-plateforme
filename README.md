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

Chaque équipe choisit **un** sujet. Le déploiement doit être automatisé de bout en bout,
dans une logique **DevSecOps**.

### Projet 1 — PaaS et infrastructure opportuniste
Prototype de **Platform as a Service (PaaS)** qui gère dynamiquement un parc de machines (les « Workers »).
- Louer les Workers à des clients pour une durée déterminée
- Assurer la continuité de service, même en cas de panne matérielle
- Infrastructure opportuniste : le serveur ne connaît pas les ressources à l'avance, elles s'enregistrent d'elles-mêmes
- Le passage de Vagrant à Docker montre comment s'adapter à des architectures hétérogènes

### Projet 2 —  "Lab hacker" de machines éphémères
Automatiser la mise à disposition, la configuration et la gestion de **machines éphémères** (conteneurs Docker).
- Environnement centralisé, sécurisé et entièrement automatisé
- Les utilisateurs réservent des machines préconfigurées, de façon simple et rapide
- Gestion robuste des ressources, sécurité renforcée et résilience face aux pannes
- Principes DevOps et microservices : automatisation, scalabilité, simplicité d'utilisation
- **Outils :** API REST (scheduler), base de données, reverse proxy, Docker, CLI dédiée

### Projet 3 — Location d'instances avec accès SSH
Application web **Flask** pour louer des machines virtuelles (des conteneurs ici).
- Connexion ou création de compte, puis accès à un tableau de bord
- Location de conteneurs de différentes distributions, pour une durée choisie
- Accès SSH fourni à chaque location
- Service résilient et hautement disponible en cas de crash ou de perte d'accès
- **4 parties :** API web, Ansible (playbooks), base de données (comptes, locations), déploiement des VM (Docker Compose)

### Projet 4 — Location de ressources pour le pentest
Scénario fictif : un pays sans RGPD ni loi restrictive. Il faut mettre en place un système
d'**emprunt de ressources informatiques** pour que des clients fassent du pentest.
- Les ressources peuvent disparaître à tout moment : il faut gérer un **pool** pour garantir l'accès au client
- Empêcher toute utilisation des ressources en dehors de la période de location
- **Mots-clés :** load balancer, serveur web, base de données, serveur VPN, pool

### Projet 5 — Conteneurs isolés pour le pentesting
Plateforme de gestion dynamique de conteneurs Docker, qui fournit des environnements isolés
pour le pentesting et l'analyse de sécurité.
- Provisionnement, surveillance et réparation automatiques, sans intervention humaine
- Isolation stricte : 1 utilisateur = 1 conteneur
- Qualité de service optimale et système entièrement reproductible (Infrastructure as Code)
- **Mots-clés:** Vagrant, Ansible, Docker, Docker Compose, Flask, PostgreSQL, Traefik

### Projet 6 — Infrastructure contrôlée par un acteur malveillant
Plateforme de démonstration d'une infrastructure contrôlée par un acteur malveillant.
- Monitoring en temps réel
- Affecter des utilisateurs à des machines sans connaître les accès du client
- Déploiement automatisé, indépendant de la plateforme de virtualisation
- Interface commune pour créer les machines virtuelles sur l'hôte
- Déploiement possible sur un hébergement centralisé (VMware, Proxmox, etc.)
- Accès au système sans passer par la ligne de commande
- Séparation entre le serveur web et la gestion de l'infrastructure
- Expiration automatique des accès utilisateurs
- Notification et alerte en cas d'indisponibilité d'un élément de l'infrastructure

---

## 📁 Organisation du dépôt

IaC-DevSecOps/
├── Cours/
├── TD-TP/
│   ├── 1-Docker-Vagrant/
│   ├── 2-Ansible/
│   └── 3-DevSecOps/
└── Projets/
    ├── Projet1-PaaS-Opportuniste/
    ├── Projet2-Lab-Hacker/
    ├── Projet3-Location-SSH/
    ├── Projet4-Pool-Pentest/
    ├── Projet5-Conteneurs-Isoles/
    └── Projet6-Infra-Malveillante/

---

## 🛠️ Prérequis

- Bases de Linux et de la ligne de commande
- Logiciels à installer : VirtualBox, Vagrant, Docker, Ansible, Git
