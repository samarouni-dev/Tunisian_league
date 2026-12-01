# ⚽ TunisianLeague

> **Le foot tunisien en direct.**
> Application web de gestion d'un championnat de football tunisien : classement, résultats, pronostics et gestion de la ligue.

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

[Objectif](#-objectif) · [Fonctionnalités](#-fonctionnalités) · [Architecture](#-architecture) · [Technologies](#-technologies-utilisées) · [Installation](#-installation) · [Commandes](#-commandes-utiles) · [Équipe](#-équipe)

---

## 🎯 Objectif

Réunir au même endroit la **gestion d'un championnat** et son **suivi par les supporters**.

---

## ✨ Fonctionnalités

| Espace | Ce qu'il permet |
|---|---|
| 🛡️ **Administrateur** | Gestion de la ligue |
| 🏟️ **Responsable d'équipe** | Gestion de son club |
| 🌍 **Interface publique** | Consultation du classement et des résultats |
| 🎯 **Supporters** | Pronostics : *« Devine la journée. Gagne des points. »* |

---

## 🧩 Architecture

```mermaid
flowchart LR
    A[Angular<br/>Interface web] -->|API| B[Spring Boot<br/>Back-end]
    B --> C[(PostgreSQL)]
    B --> D[(Redis)]
    B --> E[RabbitMQ]
```

---

## 🛠️ Technologies utilisées

| Couche | Technologies |
|---|---|
| **Front-end** | Angular · TypeScript |
| **Back-end** | Spring Boot |
| **Base de données** | PostgreSQL |
| **Cache** | Redis |
| **Messagerie** | RabbitMQ |

---

## 🚀 Installation

### Prérequis

- [Node.js](https://nodejs.org/) et [Angular CLI](https://angular.dev/tools/cli)
- Le back-end Spring Boot lancé, avec PostgreSQL, Redis et RabbitMQ disponibles

### Lancer le front-end

```bash
git clone https://github.com/samarouni-dev/Tunisian_league.git
cd Tunisian_league
npm install
ng serve
```

L'application est disponible sur **http://localhost:4200**

## 🧰 Commandes utiles

| Commande | Rôle |
|---|---|
| `ng serve` | Lance le serveur de développement (rechargement automatique) |
| `ng build` | Compile le projet dans le dossier `dist/` |
| `ng test` | Lance les tests unitaires avec [Vitest](https://vitest.dev/) |

---

## 👥 Équipe

| Membre | Profil |
|---|---|
| **Samar Ouni** | [@samarouni-dev](https://github.com/samarouni-dev) |
| **Rayen Khlifi** | [@Ryankhlifi](https://github.com/Ryankhlifi) |
| **Youssef Kanoun** | [@yoyeonn](https://github.com/yoyeonn) |
| **Yassine Bouchoucha** | — |

---

*Projet réalisé dans le cadre de nos études en Technologie de l'informatique · ISET Charguia*
