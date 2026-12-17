# ShopLoc - ADR

Ce fichier regroupe les décisions d'architecture prises par l'équipe 5YNC sur ShopLoc. Pour chacune, on garde la même trame : le contexte, les options qu'on a regardées, ce qu'on a choisi, pourquoi, et ce que ça implique.

On ne réécrit pas une décision quand elle change. On en ajoute une nouvelle, et l'ancienne est marquée comme remplacée (c'est le cas de l'ADR-15).

| N° | Décision | Statut |
|---|---|---|
| 01 | Découpage en microservices par domaine | Acceptée |
| 02 | Un dépôt par service, un POM parent commun | Acceptée |
| 03 | Configuration centralisée (Spring Cloud Config) | Acceptée |
| 04 | API Gateway comme seul point d'entrée | Acceptée |
| 05 | Keycloak pour l'authentification | Acceptée |
| 06 | Identité transmise par la Gateway (`X-User-Id`, `X-User-Role`) | Acceptée |
| 07 | Pas d'inscription publique pour la collectivité | Acceptée |
| 08 | Appels REST synchrones entre services | Acceptée |
| 09 | Commande et stock : pas de saga | Acceptée |
| 10 | Un PostgreSQL, un schéma par service | Acceptée |
| 11 | Schéma généré par Hibernate | Acceptée |
| 12 | Commande figée au moment de l'achat, annulation logique | Acceptée |
| 13 | Service governance pour valider les commerçants | Acceptée |
| 14 | Code organisé en couches | Acceptée |
| 15 | Docker Compose sur une VM | Remplacée par 16 |
| 16 | Kubernetes (k3s) sur 3 VM | Acceptée |
| 17 | CI/CD GitHub Actions et runner sur le cluster | Acceptée |
| 18 | Sauvegardes et gestion des secrets | Acceptée |

---

## ADR-01 : Découpage en microservices par domaine

*Octobre 2026 · Acceptée*

**Contexte.** Le sujet GLOP impose une architecture distribuée. On est plusieurs à développer en même temps, et on voulait éviter de se marcher dessus dans le même code.

**Options.** Un monolithe modulaire ; des services découpés par couche technique ; des services découpés par domaine métier.

**Décision.** On découpe par domaine métier :

- `identity-service` (8083) : inscription, connexion, profil
- `catalog-service` (8081) : commerces, catégories, articles, stock
- `order-service` (8082) : panier et commandes
- `governance-service` (8084) : validation des commerçants par la collectivité

Deux services techniques s'y ajoutent : `api-gateway` (8080) et `config-server` (8888). Le front (`shoploc-frontend`) tourne sur le port 3000.

**Pourquoi.** Chaque domaine a ses propres données et ses propres règles. Ça nous permet aussi d'avoir un responsable par service et de livrer une fonctionnalité sans toucher au code des autres.

**Conséquences.** Le prix à payer, c'est le réseau entre les services (voir ADR-08 et 09), plus de configuration et un déploiement plus lourd. Une fonctionnalité qui traverse plusieurs services, comme la validation d'un commerçant, demande plusieurs PR à coordonner.

---

## ADR-02 : Un dépôt par service, un POM parent commun

*Octobre 2026 · Acceptée*

**Contexte.** Tous les services Java doivent utiliser les mêmes versions de Java, Spring Boot et Spring Cloud. Si chacun gère les siennes, elles finissent par diverger.

**Options.** Un monodépôt avec des modules Maven ; un dépôt par service sans rien de commun ; un dépôt par service avec un POM parent partagé.

**Décision.** Un dépôt par service dans l'organisation `5ync-shoploc`, et un dépôt `shoploc-parent` qui contient le POM parent. Il fixe Java 21, Spring Boot 4.1, Spring Cloud 2025.1 et les plugins de build. Il est publié sur GitHub Packages quand on pose une étiquette `v*`.

On a choisi Java/Spring plutôt que Node ou Go parce que c'est ce que toute l'équipe maîtrise. Spring Cloud nous donne aussi directement le Config Server et la Gateway.

**Conséquences.** Une montée de version se fait à un seul endroit. En contrepartie, il faut un jeton GitHub (`GH_PACKAGES_TOKEN`) pour builder, même en local. Autre conséquence du choix de Java : chaque service consomme entre 300 et 450 Mo de mémoire, ce qui a beaucoup compté pour le cluster (ADR-16).

---

## ADR-03 : Configuration centralisée (Spring Cloud Config)

*Octobre 2026 · Acceptée*

**Contexte.** Les ports, l'URL de la base et les adresses des autres services ne sont pas les mêmes sur nos postes, dans Docker Compose et dans Kubernetes.

**Options.** Modifier les `application.yml` à chaque environnement ; tout passer en variables d'environnement ; un Config Server avec des valeurs par défaut surchargeables.

**Décision.** Le `config-server` (profil `native`) sert les fichiers `configurations/shoploc-<service>.yaml`. Les valeurs qui changent selon l'environnement sont écrites avec une valeur par défaut pour le local, par exemple `${DB_URL:jdbc:postgresql://localhost:5432/shoploc-db}`. En production, on les surcharge par des variables d'environnement. On ne touche pas aux `application.yml` des services.

**Conséquences.** Toute la configuration est à un seul endroit et passe en relecture de PR comme le reste du code. Par contre, le Config Server doit démarrer avant tout le monde. On l'a appris à nos dépens : au premier déploiement, des services ont démarré sans leur configuration. Depuis, l'import est obligatoire en production, et un service qui ne trouve pas sa configuration redémarre jusqu'à ce que le Config Server réponde.

---

## ADR-04 : API Gateway comme seul point d'entrée

*Octobre 2026 · Acceptée*

**Contexte.** On ne voulait pas que le front connaisse l'adresse de chaque service, ni refaire la vérification des jetons dans chacun.

**Options.** Le front appelle directement les services ; un reverse proxy (Nginx, Traefik) ; Spring Cloud Gateway.

**Décision.** Spring Cloud Gateway (WebFlux), qui route selon le chemin :

- `/api/products/**` et `/api/commerces/**` vers catalog
- `/api/order/**` vers order
- `/api/identity/**` vers identity
- `/api/governance/**` vers governance

Elle regroupe aussi les Swagger des services dans un seul `/swagger-ui.html`. Côté front, Next.js redirige `/api` vers la Gateway, donc il n'y a pas de souci de CORS.

**Conséquences.** Comme toutes les requêtes passent par la Gateway, elle tourne en au moins 2 copies (ADR-16). Ses routes sont larges, ce qui pose un problème de sécurité expliqué dans l'ADR-08.

---

## ADR-05 : Keycloak pour l'authentification

*Novembre 2026 · Acceptée*

**Contexte.** Il faut des comptes, des mots de passe et quatre rôles : CLIENT, COMMERCANT, COLLECTIVITE et ADMIN. Écrire nous-mêmes le hachage des mots de passe et la génération des jetons, c'était risqué.

**Options.** Une authentification maison avec Spring Security et des JWT signés par nos soins ; un service en ligne (Auth0, Firebase) ; Keycloak hébergé chez nous.

**Décision.** Keycloak 26.4, avec un realm `shoploc` et un client `shoploc-identity`. Le realm est versionné dans `realm-shoploc.json` et importé au démarrage.

L'`identity-service` sert d'intermédiaire. Il crée les comptes via l'API d'administration de Keycloak, récupère les jetons et garde une copie du profil dans la table `identity.utilisateur`.

**Pourquoi.** Keycloak est gratuit, suit les standards (OpenID Connect) et s'héberge sur notre cluster. Passer par l'identity-service permet au front de ne voir qu'une API simple.

**Conséquences.**

- Keycloak prend entre 512 et 768 Mo de mémoire.
- L'utilisateur existe à deux endroits, dans Keycloak et dans notre table. Si l'attribution du rôle échoue à l'inscription, on supprime le compte Keycloak pour ne pas laisser un compte sans rôle.
- En local, Keycloak tourne en mode `start-dev` : les comptes disparaissent si son conteneur est recréé. Plusieurs d'entre nous se sont fait avoir.

---

## ADR-06 : Identité transmise par la Gateway (`X-User-Id`, `X-User-Role`)

*Novembre 2026 · Acceptée*

**Contexte.** Au début, catalog et order lisaient l'utilisateur dans des en-têtes `X-User-Id` / `X-User-Role` envoyés par le front. N'importe qui pouvait donc mettre l'identifiant d'un autre et se faire passer pour lui.

**Options.** Faire valider le JWT par chaque service (Spring Security partout) ; le faire valider une seule fois par la Gateway, qui transmet ensuite l'identité.

**Décision.** La Gateway s'en charge, avec le filtre `JwtIdentityFilter`. Elle vérifie le jeton Keycloak. Elle supprime toujours les en-têtes `X-User-*` envoyés par le client, puis les réécrit à partir du jeton s'il est valide. Le nom du client part aussi en `X-User-Name`, pour l'affichage côté commerçant.

**Pourquoi.** Les services lisaient déjà ces en-têtes, donc on n'a rien eu à changer de leur côté.

**Conséquences.** Ça ne tient que si les services ne sont pas joignables directement. C'est le cas dans le cluster, où seuls le front et la Gateway sont exposés. Il faut aussi que la Gateway arrive à joindre Keycloak : quand `KEYCLOAK_URL` était mal réglée, on avait l'erreur « Missing X-User-Id or X-User-Role header » sur toutes les pages connectées.

---

## ADR-07 : Pas d'inscription publique pour la collectivité

*Décembre 2026 · Acceptée*

**Contexte.** La collectivité est le super admin de ShopLoc : c'est elle qui valide les commerçants. Pourtant, le formulaire d'inscription proposait ce rôle à tout le monde, et l'API acceptait même ADMIN.

**Options.** Cacher le rôle dans le formulaire ; le cacher et en plus le refuser côté API.

**Décision.** Les deux. Le formulaire ne propose que Client et Commerçant. L'API `POST /api/identity/auth/register` répond 400 pour COLLECTIVITE et ADMIN, avant de créer quoi que ce soit dans Keycloak. Ces comptes-là se créent à la main, dans la console Keycloak.

**Pourquoi.** Si on cache seulement le rôle dans le formulaire, il suffit d'appeler l'API directement pour contourner la règle.

---

## ADR-08 : Appels REST synchrones entre services

*Novembre 2026 · Acceptée*

**Contexte.** Order a besoin du prix, du stock et du commerçant d'un article, puis doit décrémenter le stock. Governance doit créer le commerce dans catalog quand une demande est acceptée. Dans les deux cas, on a besoin de la réponse tout de suite.

**Options.** REST synchrone ; messagerie asynchrone (RabbitMQ, Kafka) ; dupliquer les données dans chaque service.

**Décision.** Du REST avec `RestClient`. Les services s'appellent directement, sans passer par la Gateway, à l'adresse donnée par le Config Server (`shoploc.catalog.base-url`).

Les endpoints réservés aux autres services sont marqués « internes » :

- `GET /api/products/{id}/internal`
- `POST /api/products/stock/decrement`
- `POST /api/commerces/internal`

Les appels ont un délai de connexion de 2 s et un délai de lecture de 5 s. Si le catalogue ne répond pas, order renvoie une erreur claire (`CatalogUnavailableException`) plutôt qu'une erreur 500. Les erreurs suivent le format `ProblemDetail` (RFC 9457).

**Pourquoi.** Nos besoins sont des questions-réponses : le client attend de savoir si sa commande est passée. Un broker de messages aurait été un composant de plus à faire tenir dans nos 8 Go. Le client HTTP est derrière une interface (`ProductCatalogClient`), ce qui permet de le remplacer facilement dans les tests.

**Conséquences.** C'est simple à suivre et à déboguer, mais si catalog tombe, on ne peut plus valider de panier. On n'a ni retry ni circuit breaker ; Resilience4j serait la suite logique.

**Problème connu, à corriger.** Comme la Gateway route tout `/api/products/**` et `/api/commerces/**`, les endpoints internes sont aussi accessibles depuis l'extérieur. En théorie, quelqu'un pourrait vider un stock ou créer un commerce sans passer par la validation de la collectivité. La correction prévue : bloquer ces chemins dans la Gateway.

---

## ADR-09 : Commande et stock : pas de saga

*Novembre 2026 · Acceptée*

**Contexte.** Quand un client valide son panier, deux services sont concernés : order enregistre la commande, catalog retire le stock. On ne peut pas faire une transaction commune à deux bases.

**Options.** Une saga avec compensation ; un commit en deux phases (XA) ; une transaction locale dans order, plus un décrément « tout ou rien » dans catalog.

**Décision.** La dernière option. Dans sa transaction, order enregistre la commande, puis appelle `stock/decrement` avec toutes les lignes. Catalog décrémente tout ou rien, avec un verrou en base : il répond 409 s'il manque du stock et 404 si un article n'existe pas. Si l'appel échoue, la transaction d'order est annulée et la commande n'est pas créée.

**Pourquoi.** Ça couvre les vrais cas d'erreur (plus de stock, catalogue indisponible) et ça empêche de vendre plus que le stock quand deux clients commandent en même temps. Le tout sans rien ajouter à l'infrastructure.

**Conséquences.** Il reste un trou : si le stock est décrémenté mais que l'enregistrement de la commande échoue juste après, le stock n'est pas rendu. De même, annuler une commande ne remet pas le stock pour l'instant. Une saga avec compensation réglerait les deux, mais on a jugé que ça n'en valait pas la peine à notre échelle.

---

## ADR-10 : Un PostgreSQL, un schéma par service

*Novembre 2026 · Acceptée*

**Contexte.** Normalement, chaque microservice a sa propre base. Mais chaque instance PostgreSQL coûte de la mémoire, et on n'a que 8 Go pour tout le projet.

**Options.** Une instance par service ; une seule base avec toutes les tables mélangées ; une instance avec un schéma par service.

**Décision.** Une base `shoploc-db` (PostgreSQL 16) avec les schémas `catalog`, `orders`, `identity` et `governance`. Chaque service n'écrit que dans le sien. Il n'y a pas de clé étrangère entre les schémas : les liens passent par des identifiants, surtout l'identifiant Keycloak de l'utilisateur. Par exemple, `commerce.id_commercant` contient ce `sub` et pas un id de notre table. Keycloak a sa propre base, `keycloak`, dans la même instance.

On a construit le MCD et le MLD ensemble avant de répartir les tables.

**Conséquences.** Une seule instance à faire tourner et à sauvegarder. Par contre, la séparation entre services est une règle d'équipe, pas une contrainte technique : un service pourrait lire le schéma d'un autre. Si besoin, on peut passer à une base par service plus tard en changeant seulement `DB_URL`.

---

## ADR-11 : Schéma généré par Hibernate

*Novembre 2026 · Acceptée*

**Contexte.** Le modèle a changé presque toutes les semaines : refonte du MCD, ajout du nom du client, etc.

**Options.** Des migrations versionnées (Flyway, Liquibase) ; laisser Hibernate créer et mettre à jour les tables (`ddl-auto: update`).

**Décision.** On laisse faire Hibernate, avec `create_namespaces` pour créer les schémas.

**Conséquences.** C'est très pratique pendant le développement. Mais `update` ne supprime et ne renomme jamais une colonne, donc certains changements ont demandé du SQL fait à la main. Pour une vraie mise en production, il faudrait passer à Flyway.

---

## ADR-12 : Commande figée au moment de l'achat, annulation logique

*Novembre 2026 · Acceptée*

**Contexte.** Une commande doit rester juste même si l'article change de prix ou disparaît ensuite. Le commerçant doit aussi pouvoir lister ses commandes sans qu'on interroge catalog et identity pour chaque ligne.

**Décision.**

- Chaque ligne de commande garde le prix et l'identifiant du commerçant au moment de l'achat. La commande garde le nom du client.
- Une commande n'est jamais supprimée. `DELETE /api/order/{id}` la passe au statut `ANNULEE` : elle disparaît chez le client et reste visible, marquée « Annulée », chez le commerçant.

Les statuts possibles : `PANIER`, `EN_ATTENTE`, `VALIDEE`, `PRETE`, `RETIREE`, `ANNULEE`. On les affiche avec des numéros du type `CMD-00012`.

**Pourquoi.** C'est le prix payé qui compte, pas le prix actuel. Et un commerçant qui a déjà commencé à préparer une commande doit voir qu'elle a été annulée, pas la voir disparaître.

**Conséquences.** Des données sont dupliquées, et c'est voulu. Il faut penser à filtrer `ANNULEE` selon l'écran.

---

## ADR-13 : Service governance pour valider les commerçants

*Décembre 2026 · Acceptée*

**Contexte.** Un commerçant ne doit pas pouvoir vendre dès son inscription : la collectivité doit d'abord valider son commerce.

**Options.** Un statut dans catalog ; la validation dans identity ; un nouveau service.

**Décision.** Un nouveau service, `governance-service`. Le commerçant dépose une demande (`EN_ATTENTE`), que la collectivité accepte (`VALIDEE`) ou refuse (`REFUSEE`). Quand elle accepte, governance crée le commerce dans catalog via `POST /api/commerces/internal`. Ses données sont dans le schéma `governance`.

**Pourquoi.** C'est un domaine à part, qui va encore grossir (suspension et désactivation de comptes sont prévues). Catalog ne reçoit ainsi que des commerces déjà validés.

**Conséquences.** Ça ajoute un service Java, donc environ 900 Mo pour 2 copies. Et c'est le même couplage synchrone que dans l'ADR-08 : si catalog ne répond pas au moment de la validation, il faut recommencer.

---

## ADR-14 : Code organisé en couches

*Octobre 2026 · Acceptée*

**Contexte.** Il fallait une organisation du code que tout le monde comprenne et retrouve d'un service à l'autre.

**Options.** L'architecture hexagonale (domain / application / infrastructure) ; les couches classiques de Spring.

**Décision.** Les couches classiques : `controller`, `service`, `repository`, `entity`, `dto`, `config` et `exception`. On ajoute un paquet quand un besoin précis apparaît (`catalog` pour le client HTTP, `security`, `keycloak`). Les appels vers un autre service passent par une interface ; c'est le seul endroit où on applique l'idée des ports et adaptateurs.

**Pourquoi.** Nos services sont petits et surtout faits de CRUD avec quelques règles métier. L'hexagonal aurait ajouté beaucoup de structure pour peu de gain, et tout le monde connaissait déjà les couches.

**Conséquences.** Nos entités JPA servent aussi de modèle métier. Si un service devient plus complexe, on pourra le faire évoluer seul vers l'hexagonal. Le détail est dans `CODE_ARCHITECTURE.md`.

---

## ADR-15 : Docker Compose sur une VM

*Novembre 2026 · Remplacée par ADR-16*

**Contexte.** Il fallait mettre le projet en ligne vite, sur une VM de l'université de 4 vCPU et 8 Go.

**Décision.** Un `docker-compose.yml` dans `shoploc-infrastructure` démarre les bases, Keycloak, le Config Server, puis les services. Les healthchecks garantissent l'ordre de démarrage.

**Pourquoi on l'a remplacé.** Ça a marché en une journée, mais tout reposait sur une seule machine : si elle tombe, le site tombe, et rien ne se relance ailleurs. Or on voulait montrer qu'on gère les pannes et les pics de charge. Le fichier Compose sert toujours pour lancer le projet en local.

---

## ADR-16 : Kubernetes (k3s) sur 3 VM

*Novembre 2026 · Acceptée*

**Contexte.** On voulait que le site tienne une forte charge et survive à la panne d'un serveur. Le tout avec le quota de l'université : 4 instances, 4 vCPU et 8 Go, sans IP publique.

**Options.**

- Docker Compose sur plusieurs VM : pas de reprise automatique.
- Docker Swarm.
- Kubernetes standard (kubeadm) : trop gourmand pour 8 Go.
- k3s, une version légère de Kubernetes.

**Décision.** k3s sur 3 VM :

| VM | Taille | Ce qui tourne dessus |
|---|---|---|
| `shoploc-k1` | 2 vCPU, 4 Go | k3s (serveur), PostgreSQL, Keycloak, Config Server |
| `shoploc-k-1` | 1 vCPU, 2 Go | services applicatifs |
| `shoploc-k-2` | 1 vCPU, 2 Go | services applicatifs |

Les manifestes sont dans `shoploc-infrastructure/k8s/`. Ce qu'on a mis en place :

- **2 copies de chaque service.** Elles sont placées si possible sur des VM différentes, et de préférence sur les deux petites, pour laisser `shoploc-k1` à la base de données.
- **Reprise après panne.** Si une VM ne répond plus, ses copies sont recréées ailleurs au bout de 30 s, au lieu de 5 min par défaut.
- **Montée en charge automatique.** Le front, la Gateway et catalog passent à 3 copies si le CPU reste au-dessus de 70 % pendant 3 minutes. Sans ce délai, le simple démarrage d'une JVM déclenchait une montée en charge.
- **Mises à jour sans coupure.** Une nouvelle copie ne reçoit du trafic qu'une fois prête, et l'ancienne n'est arrêtée qu'après.
- **Accès.** Le site est servi sur le port 80 de n'importe quelle VM, via le Traefik intégré à k3s.

**Pourquoi.** k3s fonctionne avec environ 500 Mo et fournit déjà tout le nécessaire : réseau, stockage, métriques. Les réplicas, la reprise et l'autoscaling répondent exactement à ce qu'on voulait montrer.

**Conséquences.**

- La panne d'une petite VM passe sans intervention, et on peut mettre à jour sans couper le site.
- **La VM principale reste un point faible.** La base, Keycloak, le Config Server et le serveur k3s sont dessus : si elle tombe, le site s'arrête. Il faudrait 3 serveurs k3s, une base répliquée et plusieurs Keycloak, ce qui est impossible avec 8 Go. On l'assume et on le présente comme une limite connue.
- Sur les VM à 1 vCPU, plusieurs JVM qui démarrent en même temps sont très lentes. Au début, Kubernetes les tuait avant la fin du démarrage. On a dû réserver plus de CPU par service et laisser jusqu'à 12 minutes pour démarrer.
- Les petites VM sont à 70-80 % de mémoire : tout nouveau service doit être dimensionné avant d'être ajouté.
- Le site est servi en HTTP, sur une adresse interne à l'université (campus ou VPN). Un nom de domaine en HTTPS avec un tunnel est possible, mais seulement avec l'accord de l'université.

---

## ADR-17 : CI/CD GitHub Actions et runner sur le cluster

*Novembre 2026 · Acceptée*

**Contexte.** On a huit dépôts à vérifier de la même façon. Et les VM ne sont pas joignables depuis Internet, donc GitHub ne peut pas se connecter au cluster pour déployer.

**Décision.**

- **Workflows communs.** Le dépôt `shoploc-ci-cd` contient les workflows réutilisables : build et tests, et construction et déploiement de l'image. Chaque service les appelle en une dizaine de lignes. SonarCloud bloque une PR qui fait baisser la qualité.
- **Branches.** Une branche par ticket Jira, une PR vers `develop` avec notre modèle de PR, puis `develop` vers `main`, relue et fusionnée par le lead dev.
- **Images.** Elles sont publiées sur GHCR avec deux étiquettes : le nom de la branche, et le sha du commit pour pouvoir revenir en arrière. Les conteneurs ne tournent pas en root.
- **Déploiement.** Un runner GitHub Actions tourne sur `shoploc-k1`. C'est lui qui va chercher les tâches chez GitHub, donc aucun port entrant n'est nécessaire. Après chaque build, il fait un `kubectl rollout restart` du service. Si c'est le Config Server qui a changé, il redémarre aussi les services Java pour qu'ils relisent leur configuration.
- **Ce qui part en ligne.** Le cluster suit `main` (`TAG=main` dans son `.env`). Les fusions sur `develop` construisent les images mais ne les déploient pas.

**Conséquences.** Une fusion sur `main` suffit pour mettre en ligne, sans coupure. Il n'y a pas d'environnement de recette en ligne : `develop` se teste en local. Une erreur dans `shoploc-ci-cd` casse la CI de tous les dépôts d'un coup. Enfin, le runner a les droits sur le cluster, donc l'accès à l'organisation GitHub doit rester limité.

---

## ADR-18 : Sauvegardes et gestion des secrets

*Novembre 2026 · Acceptée*

**Contexte.** Toutes les données sont sur le disque de `shoploc-k1`. Les dépôts sont publics, et au début un `.env` avec des mots de passe avait été commité par erreur.

**Décision.**

- **Sauvegardes.** Chaque nuit à 3 h, une tâche Kubernetes (`CronJob`) fait un `pg_dump` des bases `shoploc-db` et `keycloak`. Les sauvegardes sont stockées sur une des petites VM, jamais sur la principale, et gardées 7 jours. Le script `k8s/sauvegarde.sh` permet de sauvegarder, lister, télécharger et restaurer.
- **Secrets.** Ils restent dans un `.env` sur la VM, qui n'est pas versionné ; seul `.env.example` est dans Git. Les mots de passe sont générés sur la VM avec `openssl rand`. `deploy.sh` les transforme en Secrets Kubernetes. Le jeton GHCR qui sert à télécharger les images suit le même chemin.

**Pourquoi.** On n'a pas la place pour une base répliquée. Une sauvegarde par nuit sur une autre machine limite la perte à une journée. Pour les secrets, ce système suffit à notre taille, sans outil dédié comme Vault.

**Conséquences.** Les sauvegardes restent dans le cloud de l'université : il vaut mieux en télécharger une de temps en temps, surtout avant la soutenance. Le `.env` de la VM est précieux : si on le perd, il faut régénérer les mots de passe. Et le jeton GHCR a une date d'expiration à surveiller.
