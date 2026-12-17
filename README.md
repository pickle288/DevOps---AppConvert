# app-convert – Application conteneurisée
##  Objectif
Ce projet a pour but de mettre en place une pipeline CI/CD complète autour d’une application Node.js conteneurisée avec Docker.
L’infrastructure s’appuie sur Jenkins pour la partie CI/CD et sur un dépôt GitHub, avec un déploiement cible sur un cluster kube.
---

## 🐳 Conteneurisation Docker
L’application est packagée dans une image Docker éxposée sur le port 8080 afin de garantir 
un environnement d’exécution identique entre les postes de développement,la CI et la production.

##  Architecture
- VM locale avec Jenkins (pipeline declarative)
- Code source hébergé sur GitHub (branching et triggers CI)
- Application Node.js (Express)
- Endpoint REST principal : /convert
---

## Workflow

- Mise en place d’un pipeline CI/CD Jenkins (lint, tests, build, push, déploiement)
- Gestion sécurisée des credentials (Jenkins credentials)
- Build et push automatisés de l’image Docker vers cluster kube
- Provisionnement et mise à jour de l’infrastructure AWS avec Terraform

---
