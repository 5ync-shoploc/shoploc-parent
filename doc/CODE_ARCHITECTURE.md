# Architecture de code de ShopLoc

---

## 1. Style d'architecture

Chaque service métier est une application **Spring Boot (Java 21)** organisée en **couches techniques** : `controller → service → repository → entity`, avec des DTO à la frontière HTTP. Le POM commun est porté par `shoploc-parent`.

| Couche | Rôle |
|---|---|
| `controller` / `dto` | Exposition REST, validation des entrées, conversion vers les objets d'échange |
| `service` | Logique métier, règles d'autorisation métier, transactions |
| `repository` | Accès aux données (Spring Data JPA) |
| `entity` | Modèle persistant et énumérations métier |

---

## 2. Vue d'ensemble des modules de code

```mermaid
flowchart LR
    subgraph Front["shoploc-frontend (Next.js / TypeScript)"]
        FE["app · components · layout · lib"]
    end
    subgraph Java["Services Java (Spring Boot 4.1 / Java 21)"]
        GW["api-gateway<br/>(WebFlux)"]
        ID["identity-service"]
        CA["catalog-service"]
        OR["order-service"]
        GO["governance-service"]
        CS["config-server"]
    end
    PARENT["shoploc-parent<br/>(POM : versions, plugins, JaCoCo, enforcer)"]

    PARENT -. "hérité par (parent POM)" .-> GW
    PARENT -.-> ID
    PARENT -.-> CA
    PARENT -.-> OR
    PARENT -.-> GO
    PARENT -.-> CS
```

Aucune bibliothèque Java métier n'est partagée entre services : un dépôt correspond à un service. Seul le POM parent est mutualisé (versions Spring Boot / Spring Cloud, Java 21, JaCoCo avec seuil de couverture de 80 %, maven-enforcer).

---

## 3. Structure type d'un service métier

### 3.1 Packages et responsabilités

Racine : `com.shoploc.shoploc<nom>service`.

| Package | Rôle | Dépend de |
|---|---|---|
| `controller` | Endpoints REST, validation `@Valid`, annotations OpenAPI. Aucune logique métier. | `service`, `dto`, `security` (order) |
| `dto` | Records Java : requêtes (`Create…Request`) et réponses (`…Response`), avec méthodes de conversion `fromEntity` / `from`. | `entity` |
| `service` | Logique métier, règles d'autorisation métier, frontières transactionnelles (`@Transactional`). | `repository`, `entity`, `dto`, `catalog/`, `exception` |
| `repository` | Interfaces Spring Data JPA (requêtes dérivées, `@Query`, verrouillage pessimiste sur le stock : verrou posé en base pour qu'une seule transaction à la fois modifie les lignes concernées). | `entity` |
| `entity` | Entités JPA et énumérations métier. | — |
| `exception` | Exceptions métier et gestion centralisée des erreurs (traduites en réponses HTTP d'erreur homogènes). | — |
| `config` | Beans Spring : OpenAPI, `WebMvcConfigurer`, sécurité. | selon le besoin |
| `catalog/` | Interface et client HTTP vers `catalog-service` (order et governance). | `exception` |

### 3.2 Diagramme de packages

```mermaid
flowchart TB
    controller --> service
    controller --> dto
    controller --> sec["security / config"]
    service --> repository
    service --> entity
    service --> dto
    service --> client["catalog/ (client HTTP)"]
    repository --> entity
    dto --> entity
    handler["exception<br/>(GlobalExceptionHandler)"] -. "traduit les exceptions de" .-> service
```

---

## 4. Détail par service

### 4.1 `shoploc-order-service` — commandes et panier

```
shoplocorderservice/
├── controller/   CartController, OrderController
├── service/      CartService, OrderService
├── repository/   OrderRepository, OrderItemRepository
├── entity/       Order, OrderItem, OrderItemId, OrderStatus
├── dto/          requêtes + réponses (client / vue commerçant)
├── catalog/      ProductCatalogClient, HttpProductCatalogClient, ProductInfo, CatalogClientConfig
├── security/     CurrentUser, CurrentUserArgumentResolver, CurrentUserHeaders, Role
├── exception/    exceptions métier + GlobalExceptionHandler
└── config/       WebConfig (enregistre le resolver), OpenApiConfig
```

Particularités : le service reçoit un objet **`CurrentUser`** (injecté dans les méthodes de controller par un `HandlerMethodArgumentResolver`) et appelle `user.requireRole(...)` pour l'autorisation par rôle. Le panier n'est pas une entité distincte : c'est une `Order` au statut `PANIER`. L'entité `Order` porte des comportements (`addItem`, `removeItem`, `recomputeTotal`).

### 4.2 `shoploc-catalog-service` — commerces, produits, catégories

```
shoploccatalogservice/
├── controller/   ProductController, CommerceController, CategoryController
├── service/      ProductService, CommerceService, CategoryService
├── repository/   ProductRepository, CommerceRepository, CategoryRepository
├── entity/       Product, Commerce, Category, OpeningHour
├── dto/          Create*/Update* (entrée), Public*Response, InternalProductResponse (sortie)
└── config/       OpenApiConfig
```

Particularités : deux familles de réponses coexistent pour un même objet, **publique** (`PublicProductResponse`, sans stock exact ni identifiant commerçant) et **interne** (`InternalProductResponse`) ; le décrément de stock est une méthode transactionnelle unique du `ProductService`. Le service n'appelle aucun autre service.

### 4.3 `shoploc-governance-service` — validation des commerçants

```
shoplocgovernanceservice/
├── controller/   ValidationController
├── service/      ValidationService
├── repository/   ValidationCommercantRepository
├── entity/       ValidationCommercant, StatutValidation
├── dto/          CreateValidationRequest, RejectValidationRequest, ValidationResponse
├── catalog/      CommerceCatalogClient, HttpCommerceCatalogClient, CatalogClientConfig
└── exception/    CatalogUnavailableException
```

Particularités : `ValidationService` porte le workflow d'une demande (`EN_ATTENTE → VALIDEE / REFUSEE`) ; l'approbation déclenche la création du commerce via le client catalogue.

### 4.4 `shoploc-identity-service` — comptes et profils (Keycloak)

Seul service organisé **par fonctionnalité** au premier niveau :

```
shoplocidentityservice/
├── auth/       AuthController, RegistrationService, Login/Register/Token DTO, RoleNotAllowedException
├── keycloak/   KeycloakAdminClient, KeycloakTokenClient, records (KeycloakUser…), exceptions
├── profile/    ProfileController, ProfileService (interface) + ProfileServiceImpl,
│               UtilisateurEntity, UtilisateurRepository, UtilisateurMapper, ProfileResponse
├── user/       Role
├── config/     SecurityConfig (resource server JWT), KeycloakClientConfig, KeycloakProperties, OpenApiConfig
└── error/      GlobalExceptionHandler
```

Particularités : `keycloak/` regroupe les clients REST vers Keycloak (administration et obtention de token). L'inscription orchestre Keycloak puis la base locale, avec une compensation (suppression du compte si l'attribution du rôle échoue). Ce service valide lui-même les JWT (Spring Security *resource server*).

### 4.5 `shoploc-api-gateway` — point d'entrée

```
shoplocapigateway/
├── ShoplocApiGatewayApplication
└── security/   JwtIdentityFilter (GlobalFilter), SecurityConfig (WebFlux, permitAll)
```

Pas de couches : un module de **configuration + un filtre**. `JwtIdentityFilter` valide le JWT s'il existe et le traduit en en-têtes d'identité (`X-User-Id`, `X-User-Role`) après avoir effacé ceux envoyés par l'appelant. Pile **réactive** (WebFlux / `Mono`), contrairement aux autres services (Spring MVC). Le routage est déclaratif (YAML), pas dans le code Java.

### 4.6 `shoploc-config-server`

Une classe `@EnableConfigServer` et des fichiers YAML par service (`resources/configurations/`). Aucun code applicatif.

---

## 5. `shoploc-frontend` — Next.js / TypeScript

Application **Next.js 13 (App Router)** avec **PrimeReact**, issue du template *Sakai*.

```
shoploc-frontend/
├── app/
│   ├── (full-page)/   auth/login, auth/register, auth/access, pages/notfound   (sans shell)
│   └── (main)/        catalogue, categories, panier, commandes, profil,
│                      commercant/…, collectivite/validations                     (avec shell)
├── components/        auth/ · catalog/ · common/ · dashboard/ · home/ · order/
├── layout/            shell (topbar, sidebar, menus, contextes de layout)
├── lib/
│   ├── api/           http.ts (apiFetch) + un module par ressource : auth, products, categories,
│   │                  commerces, orders, profile, governance
│   ├── auth/          session.ts, CurrentUserContext.tsx, useAuthForm.ts
│   └── catalog/ · order/   helpers (catégories, formatage, recherche)
└── types/
```

```mermaid
flowchart TB
    pages["app/ (pages, routes)"] --> comps["components/"]
    pages --> api["lib/api/*"]
    pages --> auth["lib/auth/*"]
    comps --> api
    comps --> auth
    api --> http["lib/api/http.ts (apiFetch, ApiError)"]
    http --> auth
    pages --> layout["layout/ (shell)"]
    comps --> helpers["lib/catalog, lib/order"]
    guard["components/auth/RequireRole"] --> auth
    pages --> guard
```

Règles définies :

- **Un seul point d'appel HTTP** : `apiFetch` (ajout des en-têtes d'identité et du jeton, gestion uniforme des erreurs renvoyées par l'API).
- **Un module `lib/api/<ressource>.ts` par domaine**, avec les types TypeScript des réponses ; les pages n'appellent jamais `fetch` directement.
- **État de session** dans un contexte React (`CurrentUserContext`) ; la protection par rôle est faite côté client par le composant `RequireRole` (confort d'affichage, la sécurité réelle reste côté services).
- Organisation des routes par **groupes** (`(full-page)` / `(main)`) pour séparer pages publiques et pages avec shell.

---

## 6. Conventions transverses

| Sujet | Convention |
|---|---|
| Gestion des erreurs | Exceptions métier traduites en réponses HTTP d'erreur normalisées par un gestionnaire centralisé. |
| DTO | `record` Java, validation Bean Validation sur les requêtes, conversion entité → DTO par méthode statique (`fromEntity`, `from`). |
| Identité de l'appelant | Services `order` / `catalog` / `governance` : lecture des en-têtes `X-User-Id` / `X-User-Role` posés par la Gateway ; `identity` : JWT validé localement. |
| Documentation d'API | Annotations springdoc/OpenAPI dans les controllers (`@Operation`, `@ApiResponse`), classe `OpenApiConfig` par service. |
| Injection | Injection par constructeur. |
| Boilerplate | Lombok (`@Data`, `@Builder`) sur les entités, tous services confondus. |
| Langue | Noms de classes en anglais ; Javadoc/commentaires en français ; colonnes et statuts métier en français (`EN_ATTENTE`, `COMMERCANT`…). |

### Organisation des tests

| Niveau | Technique | Exemples |
|---|---|---|
| Unitaire service | JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`) | `OrderServiceTest`, `ValidationServiceTest`, `ProfileServiceTest` |
| Controller | MockMvc (`order`, `identity`, avec `@Import(SecurityConfig.class)` pour `identity`) ; tests de controller sans MockMvc dans `catalog` et `governance` | `OrderControllerTest`, `AuthControllerTest`, `ProductControllerTest` |
| Client externe | Test du client HTTP isolé | `HttpProductCatalogClientTest`, `KeycloakAdminClientTest` |
| Intégration | `@SpringBootTest`, profil `test`, Testcontainers (order) ; le client catalogue est remplacé par `FakeProductCatalogClient` | `OrderFlowIntegrationTest`, `CartFlowIntegrationTest`, `StockDecrementIntegrationTest` |

Qualité : seuil de couverture **80 %** imposé par JaCoCo dans le POM parent ; workflows CI/CD GitHub Actions dans chaque dépôt.

---

## 7. Règles pour ajouter du code

1. **Un endpoint** = méthode de `controller` (validation + délégation) → méthode de `service` (règles + transaction) → `repository`. Aucune logique dans le controller.
2. **Ne jamais exposer une entité JPA** : créer un `record` de réponse dans `dto/` et le convertir dans le service ou par `fromEntity`.
3. **Erreurs métier** : lever une exception dédiée dans `exception/`, traduite par le gestionnaire d'erreurs centralisé (modèle : `order-service`).
4. **Nouvel appel vers un autre service** : une interface dans un package `catalog/`-like, un `Http*Client`, un `*ClientConfig` et un modèle propre au consommateur ; toute erreur HTTP est traduite en exception métier ; prévoir un faux pour les tests.
5. **Identité de l'appelant** : utiliser le mécanisme `CurrentUser` / `CurrentUserArgumentResolver` plutôt que relire les en-têtes dans les controllers.
6. **Tests** : un test unitaire de service (Mockito) et un test de controller par fonctionnalité ; couverture ≥ 80 %.
7. **Front** : tout appel HTTP passe par un module de `lib/api/` et `apiFetch` ; les pages protégées sont enveloppées dans `RequireRole`.
