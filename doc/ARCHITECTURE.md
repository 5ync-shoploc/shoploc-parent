# ShopLoc - Architecture micro-services

## 1. Vue d'ensemble

ShopLoc est découpé en micro-services Spring Boot, derrière une API Gateway unique. Le frontend React JS n'appelle que la gateway. L'authentification est déléguée à Keycloak (JWT), la configuration est centralisée (Spring Cloud Config) et les événements métier transitent par Kafka.

### Diagramme des micro-services et de leurs interactions

```mermaid
    flowchart TB
    FE["Frontend<br/>React JS"]

    subgraph EDGE["Point d'entrée"]
        GW["api-gateway<br/>routage + vérification JWT"]
    end

    subgraph INFRA["Infrastructure"]
        CFG["config-server<br/>"]
        KC["identity-service<br/>Keycloak"]
        KAFKA{{"Kafka<br/>broker d'événements"}}
    end

    subgraph METIER["Services métier (Spring Boot)"]
        CAT["catalog-service"]
        ORD["order-service"]
        PAY["payment-service"]
        LOY["loyalty-service"]
        GOV["governance-service"]
        ADM["admin-service"]
        NOT["notification-service"]
    end

    KCDB[("keycloak-db<br/>PostgreSQL")]
    DB[("shoploc-db<br/>PostgreSQL partagée")]

    FE -- "REST / HTTPS" --> GW
    FE -. "login" .-> KC
    GW -- "REST" --> CAT
    GW -- "REST" --> ORD
    GW -- "REST" --> PAY
    GW -- "REST" --> LOY
    GW -- "REST" --> GOV
    GW -- "REST" --> ADM
    GW -. "clés publiques JWT" .-> KC

    ORD -- "REST : stock / prix" --> CAT
    ORD -- "REST : paiement" --> PAY
    GOV -- "REST : activer/désactiver compte" --> KC

    ORD -- "OrderValidated" --> KAFKA
    CAT -- "StockOut" --> KAFKA
    LOY -- "VFPStatusChanged" --> KAFKA
    KAFKA -- "OrderValidated" --> LOY
    KAFKA -- "OrderValidated, StockOut,<br/>VFPStatusChanged" --> NOT
    KAFKA -- "VFPStatusChanged" --> ADM

    KC --> KCDB
    CAT --> DB
    ORD --> DB
    PAY --> DB
    LOY --> DB
    GOV --> DB
    ADM --> DB

    CFG -. "configuration au démarrage" .-> GW
    CFG -.-> CAT
    CFG -.-> ORD
    CFG -.-> PAY
    CFG -.-> LOY
    CFG -.-> GOV
    CFG -.-> ADM
    CFG -.-> NOT
```

Légende : trait plein = appel synchrone ou flux de données ; trait en pointillés = interaction technique (config, authentification) ; hexagone = broker Kafka ; cylindre = base de données.

## 2. Responsabilités des services

| Service | Responsabilité | Base de données |
|---|---|---|
| **identity-service** (Keycloak) | Authentification, login, mot de passe oublié, gestion des rôles | `keycloak-db` (dédiée) |
| **config-server** (Spring Cloud Config) | Configuration centralisée de tous les services | — |
| **api-gateway** | Point d'entrée unique, routage, vérification des JWT | — |
| **catalog-service** | Produits, détail produit, gestion des articles, tableau de bord commerçant, stock | `shoploc-db` |
| **order-service** | Panier, commande, orchestration du click & collect, itinéraire | `shoploc-db` |
| **payment-service** | Paiement en ligne, chargement de la carte, interface de banque simulée | `shoploc-db` |
| **loyalty-service** | Points, statut VFP, catalogue de cadeaux, échanges, stationnement offert (déclenché par le statut VFP) | `shoploc-db` |
| **governance-service** | Valider / désactiver un compte commerçant | `shoploc-db` |
| **admin-service** | Indicateurs, sondages, relances, offres promotionnelles | `shoploc-db` |
| **notification-service** | Envoi d'emails / push (horaires, rupture de stock, relance) | — (consomme Kafka) |

### Bases de données

- `keycloak-db` (PostgreSQL) : dédiée à `identity-service`, isolée des données métier.
- `shoploc-db` (PostgreSQL) : base commune partagée par les services métier (`catalog`, `order`, `payment`, `loyalty`, `governance`, `admin`).

Point d'attention : la base partagée simplifie le projet, mais couple les services par le schéma. Pour limiter ce risque, chaque service ne lit et n'écrit que dans ses propres tables (un schéma ou un préfixe de tables par service) et les échanges entre services passent par les API ou par Kafka, jamais par des jointures croisées.

## 3. Choix de communication

### 3.1 Communication synchrone (REST / HTTPS)

Utilisée quand l'appelant a besoin de la réponse immédiatement pour continuer.

| Appel | Pourquoi synchrone |
|---|---|
| Frontend → `api-gateway` → services | Requête / réponse de l'utilisateur (consulter le catalogue, passer commande, etc.) |
| `order-service` → `catalog-service` | Vérifier stock et prix avant de valider le panier |
| `order-service` → `payment-service` | Le résultat du paiement conditionne la validation de la commande |
| `governance-service` → `identity-service` | Activer ou désactiver le compte commerçant dans Keycloak |

Sécurité : le JWT émis par Keycloak est vérifié par la gateway ; les services en aval font confiance à la gateway et lisent les rôles dans le token.

### 3.2 Communication asynchrone (Kafka)

Utilisée pour les effets de bord qui ne doivent ni bloquer l'utilisateur ni créer de dépendance forte entre services : le producteur publie un fait, les consommateurs réagissent à leur rythme.

| Topic | Producteur | Consommateurs | Effet |
|---|---|---|---|
| `OrderValidated` | `order-service` | `loyalty-service`, `notification-service` | Ajout de points de fidélité ; confirmation de commande |
| `StockOut` | `catalog-service` | `notification-service` | Alerte de rupture de stock |
| `VFPStatusChanged` | `loyalty-service` | `admin-service`, `notification-service` | Mise à jour des indicateurs ; notification du client |

### 3.3 Justification

- **Synchrone** pour le chemin critique de la commande : la cohérence immédiate compte (stock, paiement).
- **Asynchrone** pour la fidélité et les notifications : une panne de `notification-service` ou `loyalty-service` ne doit pas empêcher un client de commander. Les événements sont conservés par Kafka et traités au retour du service.
- **Couplage réduit** : `order-service` ne connaît pas `loyalty-service` ; il publie `OrderValidated`. On peut ajouter un consommateur sans modifier le producteur.
- **Compromis** : la cohérence entre services devient éventuelle (les points peuvent apparaître avec un léger délai), ce qui est acceptable pour la fidélité.
