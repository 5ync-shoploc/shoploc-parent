# DATA.md — Persistance des données (ShopLoc)

> Documente uniquement ce qui est implémenté à date du MVP. Les éléments
> prévus mais non encore faits sont listés en fin de document (§ Limites).

## 1. Choix technique

- **SGBD** : PostgreSQL 16, une seule instance partagée (conteneur
  `shoploc-db`, base `shoploc-db`), avec **un schéma dédié par service**
  (catalog, orders, identity, governance).
- **Keycloak** a sa propre base Postgres séparée (conteneur `keycloak-db`,
  base `keycloak`), gérée entièrement par Keycloak — aucun schéma
  applicatif dedans.
- **Pourquoi une base partagée plutôt qu'une base par service** : pour le
  MVP, un seul conteneur Postgres à démarrer/sauvegarder/superviser plutôt
  que quatre. L'isolation logique est quand même assurée par les schémas :
  chaque service ne lit/écrit que le sien, aucune clé étrangère SQL ne
  traverse les schémas. Rien n'empêche de séparer plus tard en bases
  distinctes sans changer le code métier (il suffirait de changer `DB_URL`
  par service).
- **Création/évolution du schéma** : chaque service JPA crée et met à jour
  son schéma automatiquement au démarrage
  (`spring.jpa.hibernate.ddl-auto: update` +
  `hibernate.hbm2ddl.create_namespaces: true`, ou
  `jakarta.persistence.create-database-schemas: true` selon le service).
  Pratique pour le MVP, mais sans outil de migration versionné — voir
  § Limites.

## 2. Modèle de données — MCD et MLD

Le découpage en schémas ci-dessous part du MCD/MLD réalisés pour ShopLoc
(dossier `merise-brouillon/`, repris ici en image, sources `.drawio`
disponibles pour modification).

**MCD** (modèle conceptuel — entités et relations, indépendant de la
technique) :

![MCD ShopLoc](images/ShopLoc_MCD.png)

**MLD** (modèle logique — tables, clés primaires/étrangères, c'est celui qui
correspond directement aux schémas `catalog`/`orders`/`identity`/`governance`
décrits en § 3) :

![MLD ShopLoc](images/ShopLoc_MLD.png)

> Différence entre les deux schémas du MLD et le découpage effectif par
> microservice : le MLD a été pensé comme un modèle relationnel unique ; le
> passage en microservices a supprimé les FK SQL qui traversaient les
> domaines (client, commerçant, paiement...), remplacées par de simples
> identifiants résolus par appel applicatif — voir § 4.

## 3. Schémas par service

### 2.1 `catalog` — shoploc-catalog-service

| Table | Colonnes principales | Remarques |
|---|---|---|
| `categorie` | `id_categorie` (PK), `libelle` | |
| `commerce` | `id_commerce` (PK), `nom`, `adresse`, `telephone`, `actif`, `id_commercant` | `id_commercant` = identifiant Keycloak du commerçant propriétaire ; pas de FK SQL vers `identity` (schéma d'un autre service) |
| `produit` | `id_produit` (PK), `nom`, `description`, `prix_unitaire`, `stock`, `seuil_alerte`, `photo_url`, `actif`, `id_commerce` (FK → `commerce`), `id_categorie` (FK → `categorie`) | |
| `horaire` | `id_horaire` (PK), `jour`, `heure_ouverture`, `heure_fermeture`, `id_commerce` (FK → `commerce`) | horaires d'ouverture d'un commerce |

### 2.2 `orders` — shoploc-order-service

| Table | Colonnes principales | Remarques |
|---|---|---|
| `commande` | `id_commande` (PK), `date_commande`, `statut`, `montant_total`, `creneau_retrait`, `id_client`, `nom_client`, `id_paiement` | `id_client` référence `identity.utilisateur` (autre service), `id_paiement` référence un futur service paiement ; aucune FK SQL, seulement applicative |
| `ligne_commande` | PK composite (`id_commande`, `id_produit`), `nom_produit`, `id_commercant`, `quantite`, `prix_unitaire` | `nom_produit`/`prix_unitaire` sont une **copie figée** du catalogue au moment de la commande (pas de FK vers `produit`) : si le prix change ensuite dans le catalogue, la commande garde l'ancien prix |

### 2.3 `identity` — shoploc-identity-service

| Table | Colonnes principales | Remarques |
|---|---|---|
| `utilisateur` | `id_utilisateur` (PK, UUID), `keycloak_id` (unique), `nom`, `prenom`, `email` (unique), `telephone`, `role` | profil applicatif lié au compte Keycloak via `keycloak_id` ; distinct de la base `keycloak` (identifiants/mots de passe gérés par Keycloak lui-même) |

### 2.4 `governance` — shoploc-governance-service

| Table | Colonnes principales | Remarques |
|---|---|---|
| `validation_commercant` | `id` (PK), `id_commercant`, `nom_commerce`, `adresse_commerce`, `telephone_commerce`, `statut` (`EN_ATTENTE`/`VALIDE`/`REFUSE`), `date_demande`, `date_decision`, `id_validateur`, `motif_refus`, `id_commerce_cree` | trace la demande d'inscription d'un commerçant et la décision d'un administrateur ; `id_commerce_cree` référence (applicativement) le commerce créé dans `catalog.commerce` une fois la demande validée |

## 4. Liens inter-schémas (pas de FK SQL inter-service)

Toutes les références qui traversent les services (`id_client`,
`id_commercant`, `id_commerce_cree`, `id_paiement`...) sont des identifiants
simples, résolus par appel applicatif (HTTP) ou copiés au moment de l'action,
jamais par une contrainte SQL — cohérent avec le découpage en microservices :
chaque service reste maître de son schéma et peut évoluer indépendamment.

## 5. Limites connues (MVP)

- **Pas d'outil de migration versionné** (Flyway/Liquibase) : le schéma est
  créé/mis à jour par Hibernate (`ddl-auto: update`). Suffisant pour le MVP,
  mais sans historique de version ni rollback propre — amélioration prévue
  après le MVP.
- **`governance-service` n'a pas encore d'entrée dans
  `shoploc-infrastructure/docker-compose.yml`** (il est bien déployé dans le
  manifeste Kubernetes `k8s/40-services.yaml`) : à ajouter au compose pour
  un déploiement Docker Compose complet.
- Pas de sauvegarde automatisée en environnement local. Sur le déploiement
  Kubernetes, une sauvegarde nocturne de `shoploc-db` et de la base Keycloak
  est en place (voir `RUN.md` / `shoploc-infrastructure/README.md`).
