# Système distribué de vérification des paiements par carte bancaire

Application de démonstration composée d'une interface web et de services Spring Boot. Un commerçant peut initier un paiement et consulter ses transactions; un administrateur peut gérer les cartes utilisées par le service bancaire simulé.

> **Important — démonstration uniquement :** ce projet n'est pas conçu pour traiter de vrais paiements. N'utilisez pas de vraies cartes, de vrais CVV ou des données personnelles. Des identifiants et secrets de développement sont actuellement présents dans le dépôt : remplacez-les et retirez-les de l'historique Git avant toute publication publique ou mise en ligne.

## Fonctionnalités

- Authentification et rôles `MERCHANT` et `BANK_ADMIN`.
- Création et suivi des demandes de paiement et de l'historique des transactions.
- Gestion administrative des cartes (création, modification, recharge et suppression).
- Génération et révocation de jetons mobiles.
- Communication entre services REST et appel RMI vers le service bancaire.

## Architecture

```text
Navigateur (React / Vite : 5173)
    ├── Auth Service (REST : 8084)
    └── Payment API (REST : 8083)
            └── Transaction Service (REST : 8082)
                    └── Bank Core Service (RMI : 1099)

Les services Java utilisent MySQL (base sdprojet).
Le Bank Core Service expose aussi une API REST d'administration (8081).
```

| Composant | Technologies | Port local |
|---|---|---:|
| `my-app/` | React, TypeScript, Vite | 5173 |
| `auth-service/` | Java 17, Spring Boot, JWT | 8084 |
| `payment-api/` | Java 17, Spring Boot | 8083 |
| `transaction-service/` | Java 17, Spring Boot | 8082 |
| `bank-core-service-rmi/` | Java 17, Spring Boot, RMI | REST 8081, RMI 1099 |
| Base de données | MySQL | 3306 |

## Prérequis

- JDK 17
- Node.js 20.19 ou plus récent et npm
- MySQL accessible localement ou via une configuration personnalisée

Les services Java incluent leur Maven Wrapper (`mvnw` / `mvnw.cmd`); une installation globale de Maven n'est donc pas nécessaire.

## Lancement en local

### 1. Préparer MySQL

Créer la base utilisée par défaut :

```sql
CREATE DATABASE sdprojet;
```

Les propriétés de connexion MySQL sont définies dans `src/main/resources/application.properties` de chacun des quatre services Java. Adaptez l'URL, le nom d'utilisateur et le mot de passe à votre installation. Hibernate crée ou met à jour les tables au démarrage.

### 2. Démarrer les services Java

Depuis la racine du dépôt, ouvrir un terminal par service. Démarrer le service bancaire d'abord afin qu'il crée le registre RMI, puis les services qui en dépendent :

```bash
cd bank-core-service-rmi && ./mvnw spring-boot:run
```

```bash
cd transaction-service && ./mvnw spring-boot:run
```

```bash
cd payment-api && ./mvnw spring-boot:run
```

```bash
cd auth-service && ./mvnw spring-boot:run
```

Sous Windows, le script `start-all.bat` lance les quatre services et l'interface dans des fenêtres séparées. Il suppose que MySQL est déjà démarré et configuré.

### 3. Démarrer l'interface

Dans un autre terminal :

```bash
cd my-app
npm install
npm run dev
```

Ouvrir ensuite [http://localhost:5173](http://localhost:5173). Les URL des services sont actuellement définies pour un environnement local dans le code; adaptez-les si votre environnement utilise d'autres hôtes ou ports.

## Parcours de paiement

1. L'utilisateur se connecte depuis l'interface.
2. L'interface envoie la demande à `payment-api`.
3. `payment-api` enregistre le paiement et transmet la demande à `transaction-service`.
4. `transaction-service` demande l'autorisation au service bancaire via RMI.
5. Le résultat est enregistré puis renvoyé à l'interface.

## Principales routes API

Les services sont prévus pour fonctionner en local; certaines routes nécessitent une authentification.

| Service | Méthode et route | Utilité |
|---|---|---|
| Auth (`8084`) | `POST /auth/register` | Créer un utilisateur |
| Auth (`8084`) | `POST /auth/login` | Ouvrir une session |
| Auth (`8084`) | `POST /auth/refresh-token` | Renouveler le jeton |
| Auth (`8084`) | `POST /auth/logout` | Fermer la session |
| Paiement (`8083`) | `POST /merchant/api/payments` | Initier un paiement |
| Paiement (`8083`) | `GET /merchant/api/payments/list` | Lister les paiements |
| Paiement (`8083`) | `GET /merchant/api/payments/{id}` | Consulter un paiement |
| Transactions (`8082`) | `POST /api/transactions` | Traiter une transaction |
| Transactions (`8082`) | `GET /api/transactions/list` | Lister les transactions |
| Cartes (`8081`) | `/admin/cards` | Routes REST d'administration des cartes |

## Tests et vérifications

Depuis le dossier du service Java concerné :

```bash
./mvnw test
```

Pour l'interface :

```bash
cd my-app
npm run build
npm run lint
```

## Sécurité et limites

- Utilisez exclusivement des données fictives : l'interface et les services manipulent des numéros de carte et des CVV sans intégration à un prestataire de paiement réel.
- Les configurations actuelles contiennent des paramètres d'authentification et des secrets de développement. Remplacez-les par des variables d'environnement ou une configuration locale non versionnée; révoquez tout secret déjà publié.
- N'exposez pas ces services sur Internet sans avoir revu l'authentification, les autorisations, la gestion des secrets, les paramètres CORS et le stockage des données.
- Aucune licence n'est définie pour le moment. Ajoutez une licence au dépôt si vous souhaitez autoriser sa réutilisation.
