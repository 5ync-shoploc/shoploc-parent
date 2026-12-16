# COMMUNICATION.md — Communication entre micro-services (ShopLoc)

## 1. Vue d'ensemble

ShopLoc utilise deux modes de communication, choisis selon le besoin métier :

| Mode | Technologie | Usage | État |
|---|---|---|---|
| Synchrone | HTTP/REST (Spring Boot) | Lectures et vérifications dont la réponse est nécessaire immédiatement (ex. `order-service` → `catalog-service`) | **Implémenté** |
| Asynchrone | Apache Kafka | Notifications, propagation d'événements métier sans attendre de réponse | **Prévu en janvier** (cf. diagramme de Gantt) |

```mermaid
flowchart LR
    UI[Front office / Back office] --> GW[API Gateway]
    GW --> CAT[catalog-service]
    GW --> ORD[order-service]
    GW --> LOY[loyalty-service]
    ORD -- "REST (synchrone)" --> CAT
    ORD -. "Kafka (prévu)" .-> K[(Kafka)]
    K -.-> LOY
    K -.-> NOT[notification]
    CFG[config-server] --- CAT
    CFG --- ORD
    KC[Keycloak / identity-service] --- GW
```

Trait plein = implémenté ; pointillés = prévu.

## 2. Communication synchrone (REST / Spring Boot)

### 2.1 Principe
Un service appelle directement l'API REST d'un autre service et attend la réponse. Le couplage est temporel : si le service appelé est indisponible, l'appelant est impacté.

### 2.2 Cas d'usage implémenté : `order-service` → `catalog-service`
Lors de la création d'une commande, `order-service` interroge `catalog-service`.

La réponse est nécessaire immédiatement pour accepter ou refuser la commande : c'est pourquoi ce flux est synchrone.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant O as order-service
    participant P as catalog-service
    C->>G: POST /api/orders
    G->>O: POST /api/orders
    O->>P: GET /api/products/{id}
    P-->>O: 200 produit (prix, stock)
    O-->>G: 201 commande créée
    G-->>C: 201
```

### 2.3 Contrats d'API
Chaque endpoint expose un contrat explicite (chemin, verbe, DTO, codes HTTP). Exemple :

| Endpoint | Description | Réponses |
|---|---|---|
| `GET /api/products` | Liste paginée des produits | 200 |
| `GET /api/products/{id}` | Détail d'un produit | 200, 404 |

- Les DTO sont distincts des entités de persistance (pas de fuite du modèle interne).
- Documentation OpenAPI/Swagger.
- Client HTTP utilisé côté `order-service` : **[RestClient / OpenFeign ]**.
## 3. Communication asynchrone (Kafka) — prévue

### 3.1 Principe
Le service émetteur publie un **événement** sur un topic Kafka puis continue sans attendre. Les services intéressés le consomment à leur rythme. Le couplage est faible : l'émetteur ne connaît pas ses consommateurs.

### 3.2 Cas d'usage prévus (exemples)
| Événement | Producteur | Consommateurs | Finalité |
|---|---|---|---|
| `OrderCreated` | `order-service` | notification, `loyalty-service` | Confirmation au client, calcul des points de fidélité |
| `OrderReadyForPickup` | `order-service` | notification | Prévenir le client que sa commande est prête (click & collect) |
| `OrderCancelled` | `order-service` | `catalog-service`, `loyalty-service` | Restituer le stock, annuler les points|

```mermaid
sequenceDiagram
    participant O as order-service
    participant K as Kafka (topic orders)
    participant L as loyalty-service
    participant N as notification
    O->>K: publish OrderCreated
    K-->>L: consume OrderCreated
    K-->>N: consume OrderCreated
    L->>L: crédite les points
    N->>N: envoie la notification
```

### 3.3 Contrat des événements (prévu)
```json
{
  "eventId": "uuid",
  "type": "OrderCreated",
  "occurredAt": "2027-01-15T10:30:00Z",
  "payload": { "orderId": 123, "customerId": "...", "total": 42.5 }
}
```
- Clé de message = `orderId` (ordre garanti par commande).
- Schéma versionné (champ `version` ou schema registry — à décider).

### 3.4 Résilience prévue
- **Idempotence** des consommateurs (via `eventId`) car Kafka garantit « au moins une fois ».
- **Retry + Dead Letter Topic** pour les messages en échec.
- **Pattern Outbox** pour garantir qu'un changement en base et la publication de l'événement restent cohérents.
- **Saga chorégraphiée** si un traitement multi-services doit être compensé (ex. annulation de commande).

### 3.5 Planning
Implémentation prévue en **janvier**, conformément au diagramme de Gantt.

## 4. Pourquoi cette répartition ? Alternatives envisagées

| Décision | Alternatives envisagées | Justification |
|---|---|---|
| REST pour les lectures bloquantes | gRPC ; tout en asynchrone | Simple, standard Spring Boot, facile à tester (Postman). gRPC apporterait de la performance mais ajoute de la complexité (Protobuf) sans besoin de volume ici. Du tout-asynchrone rendrait compliquée une vérification dont la réponse est requise immédiatement. |
| Kafka pour les événements | RabbitMQ ; tout en REST | Kafka : log persistant et rejouable, bon découplage, déjà prévu dans l'infrastructure. RabbitMQ aurait suffi pour de simples notifications, mais Kafka permet de rejouer des événements et de faire évoluer l'architecture. Tout en REST créerait un couplage fort (si le service de notification tombe, la commande échoue). |
| Choix du moment (asynchrone en janvier) | Tout implémenter d'emblée | Priorité au flux métier de base (commande ↔ catalogue) ; l'asynchrone s'ajoute ensuite sans modifier les contrats REST existants. |

## 5. Limites connues
- L'appel synchrone `order-service` → `catalog-service` crée une dépendance de disponibilité tant que la résilience n'est pas complète.
- La communication asynchrone n'est pas encore implémentée : les sections 3.x décrivent la conception cible, pas l'existant.
 