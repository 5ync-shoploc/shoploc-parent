# SopLoc — Démarrer ShopLoc (Run)

> Documente uniquement ce qui est en place à date du MVP (docker-compose
> `shoploc-infrastructure`, lancement local service par service).
> Le déploiement Kubernetes existe aussi (`shoploc-infrastructure/k8s/`) ;
> il est seulement résumé ici, le détail est dans le README de ce dépôt.

## 1. Services et ports

| Service | Dépôt | Port | Dépend de |
|---|---|---|---|
| `shoploc-db` (PostgreSQL) | — | 5432 | — |
| `keycloak-db` (PostgreSQL) | — | 5432 (interne) | — |
| `keycloak` | shoploc-identity-service (dev) / shoploc-infrastructure (prod) | 8180 | `keycloak-db` |
| `config-server` | shoploc-config-server | 8888 | — |
| `catalog-service` | shoploc-catalog-service | 8081 | `shoploc-db`, `config-server` |
| `order-service` | shoploc-order-service | 8082 | `shoploc-db`, `config-server`, `catalog-service` (appel HTTP) |
| `identity-service` | shoploc-identity-service | 8083 | `shoploc-db`, `config-server`, `keycloak` |
| `governance-service` | shoploc-governance-service | 8084 | `shoploc-db`, `config-server`, `catalog-service` (appel HTTP) |
| `api-gateway` | shoploc-api-gateway | 8080 | `config-server`, les 4 services ci-dessus, `keycloak` |
| `frontend` | shoploc-frontend | 3000 (dev) / 80 (docker) | `api-gateway` |

## 2. Ordre de démarrage (obligatoire)

1. **`shoploc-db` et `keycloak-db`** (PostgreSQL) — doivent être prêts
   (healthcheck `pg_isready`) avant tout le reste.
2. **`keycloak`** — dépend de `keycloak-db` ; importe le realm
   (`realm-shoploc.json`) à son premier démarrage.
3. **`config-server`** — tous les autres services lisent leur configuration
   dessus au démarrage (`spring.config.import: optional:configserver:...`).
   ⚠️ Piège identifié : si un service démarre **avant** que le config-server
   soit prêt, l'import étant `optional`, il démarre quand même mais **sans
   aucune configuration**, silencieusement. Pour l'`api-gateway` en
   particulier, cela veut dire **zéro route** et tout répond 404 — il faut
   alors le redémarrer une fois le config-server up. Toujours attendre que
   le config-server ait fini de démarrer avant de lancer les autres.
4. **`catalog-service`, `order-service`, `identity-service`,
   `governance-service`** — peuvent démarrer en parallèle une fois le
   config-server prêt.
5. **`api-gateway`** — a besoin des URL des 4 services ci-dessus et de
   Keycloak.
6. **`frontend`** — appelle l'`api-gateway`.

En Docker Compose, cet ordre est déjà imposé par `depends_on` +
`healthcheck`/`condition` dans `docker-compose.yml` ; en lancement local
(sans Docker), c'est à faire manuellement dans cet ordre.

## 3. Lancer avec Docker Compose (déploiement complet, dépôt `shoploc-infrastructure`)

```bash
cd shoploc-infrastructure
cp .env.example .env      # renseigner DB_USER, DB_PASSWORD, KEYCLOAK_DB_PASSWORD,
                           # KEYCLOAK_ADMIN_PASSWORD, IDENTITY_CLIENT_SECRET
docker compose pull
docker compose up -d
docker compose ps
```

⚠️ **`governance-service` n'est pas encore un service du
`docker-compose.yml`** (il l'est dans le manifeste Kubernetes
`k8s/40-services.yaml`) : avec cette commande, il faut le lancer à part (voir
§ 4) pour l'instant.

Commandes utiles :

| Besoin | Commande |
|---|---|
| État des services | `docker compose ps` |
| Logs d'un service | `docker compose logs -f order-service` |
| Mettre à jour un service | `docker compose pull order-service && docker compose up -d order-service` |
| Revenir à une version | `TAG=<sha du commit>` dans `.env`, puis `docker compose up -d` |
| Tout arrêter (données gardées) | `docker compose down` |
| Tout effacer, bases comprises | `docker compose down -v` |

Seul le frontend est exposé publiquement (port 80) ; Postgres, la Gateway et
les services métier ne sont joignables qu'à l'intérieur du réseau Docker.

## 4. Lancer en local (développement, sans tout Docker)

Prérequis : PostgreSQL 16 installé localement (service système ou conteneur),
avec une base `shoploc-db` créée ; Java 21+/Maven ; Node.js pour le frontend.

1. **Keycloak** (dépôt `shoploc-identity-service`) :
   ```bash
   cd shoploc-identity-service
   docker compose up -d        # Keycloak seul, http://localhost:8180
   ```
2. **`shoploc-config-server`** (port 8888) :
   ```bash
   cd shoploc-config-server
   ./mvnw spring-boot:run
   ```
   Attendre qu'il soit up avant de lancer les services suivants.
3. **Services métier** — pour chacun, copier `.env.example` en `.env`
   (identifiants Postgres locaux) puis démarrer (peuvent être lancés en
   parallèle) :
   ```bash
   cd shoploc-catalog-service   && ./mvnw spring-boot:run   # port 8081
   cd shoploc-order-service     && ./mvnw spring-boot:run   # port 8082 (pas de .env : variables par défaut ou export manuel)
   cd shoploc-identity-service  && ./mvnw spring-boot:run   # port 8083
   cd shoploc-governance-service && ./mvnw spring-boot:run  # port 8084
   ```
4. **`shoploc-api-gateway`** (port 8080) :
   ```bash
   cd shoploc-api-gateway
   ./mvnw spring-boot:run
   ```
5. **`shoploc-frontend`** (port 3000) :
   ```bash
   cd shoploc-frontend
   npm install
   npm run dev
   ```

## 5. Vérifier que tout tourne

- Swagger agrégé (4 contrats : Identity / Catalog / Order / Governance) :
  `http://localhost:8080/swagger-ui.html`
- Frontend : `http://localhost:3000` (local) ou `http://localhost` (Docker)
- Console d'administration Keycloak : `http://localhost:8180`

## 6. Déploiement cloud (résumé)

Un déploiement Kubernetes (k3s, 3 VM OpenStack de l'université) existe aussi
dans `shoploc-infrastructure/k8s/` : 2 copies de chaque service applicatif,
reprise automatique, montée en charge automatique, sauvegarde nocturne de la
base. Détail complet (commandes `kubectl`, sauvegarde/restauration) dans
`shoploc-infrastructure/README.md`.
