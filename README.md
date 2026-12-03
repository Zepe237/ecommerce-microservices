# E-commerce Platform

[![CI](https://github.com/Zepe237/ecommerce-microservices/actions/workflows/ci.yml/badge.svg)](https://github.com/Zepe237/ecommerce-microservices/actions/workflows/ci.yml)
[![Release](https://github.com/Zepe237/ecommerce-microservices/actions/workflows/release.yml/badge.svg)](https://github.com/Zepe237/ecommerce-microservices/actions/workflows/release.yml)

Backend e-commerce découpé en sept microservices Spring Boot derrière une API Gateway. Les services échangent de façon synchrone par HTTP (OpenFeign) quand une réponse immédiate est nécessaire, et de façon asynchrone par Apache Kafka pour tout ce qui peut se faire après coup.

Le projet sert de terrain d'application aux problématiques concrètes d'une architecture distribuée :

- **une base de données par service**, sans base partagée ni clé étrangère entre services ;
- **la cohérence entre services** sans transaction distribuée : une saga orchestrée pour le paiement, avec réservation atomique du stock et compensations ;
- **l'idempotence** des consommateurs Kafka et des paiements ;
- **la panne d'un service dépendant** : circuit breakers et réponses 503 explicites ;
- **la livraison** : CI sur chaque pull request, images Docker versionnées, déploiement Kubernetes ;
- **l'ouverture aux assistants IA** : le catalogue est exposé comme serveur MCP.

![Architecture](docs/architecture.png)

## Sommaire

- [Services](#services)
- [Passage d'une commande : la saga de paiement](#passage-dune-commande--la-saga-de-paiement)
- [Résilience](#résilience)
- [IA : le catalogue exposé en MCP](#ia--le-catalogue-exposé-en-mcp)
- [Stack technique](#stack-technique)
- [Démarrage local](#démarrage-local)
- [Scénario de test](#scénario-de-test)
- [Identité et accès](#identité-et-accès)
- [CI/CD et Kubernetes](#cicd-et-kubernetes)
- [Dépannage](#dépannage)
- [Conventions](#conventions)
- [Tests](#tests)
- [Structure du dépôt](#structure-du-dépôt)
- [Limites connues et feuille de route](#limites-connues-et-feuille-de-route)

## Services

| Service | Port | Responsabilité | Stockage |
|---|---|---|---|
| `api-gateway` | 8080 | Point d'entrée unique : validation des tokens, contrôle d'accès, routage | aucun |
| `order-service` | 8081 | Orchestre la commande : panier, réservation du stock, décision après paiement, expiration des commandes non payées | PostgreSQL |
| `cart-service` | 8082 | Panier du client, avec copie du nom et du prix au moment de l'ajout | Redis |
| `product-service` | 8083 | Catalogue produits, exposé aussi aux assistants IA (serveur MCP) | MongoDB |
| `inventory-service` | 8084 | Niveaux de stock, réservations atomiques, validation ou libération du stock réservé | PostgreSQL |
| `customer-service` | 8085 | Profils clients | PostgreSQL |
| `notification-service` | 8086 | Courriels de confirmation et historique des envois | MongoDB |
| `payment-service` | 8087 | Paiement d'une commande, unique par commande ; prestataire simulé ou Stripe | PostgreSQL |

Chaque service possède sa propre base et n'accède jamais à celle d'un autre. Les références entre services (`customerId`, `productId`, `orderId`) sont de simples identifiants, sans clé étrangère.

### Communications

| Appelant | Appelé | Mode | Usage |
|---|---|---|---|
| cart-service | product-service | HTTP (Feign) | Valider le produit, récupérer nom et prix |
| order-service | cart-service | HTTP (Feign) | Lire le panier au moment de la commande |
| order-service | inventory-service | HTTP (Feign) | Réserver le stock de tout le panier, tout ou rien |
| payment-service | order-service | HTTP (Feign) | Lire la commande à payer et son montant |
| notification-service | customer-service | HTTP (Feign) | Résoudre l'adresse e-mail du client |
| payment-service | topic `payment.completed` | Kafka | Annoncer le résultat d'un paiement |
| order-service | topics `order.confirmed` / `order.cancelled` | Kafka | Annoncer la décision sur la commande |
| inventory-service | `order.confirmed` / `order.cancelled` | Kafka | Valider ou libérer le stock réservé |
| cart-service | `order.confirmed` | Kafka | Vider le panier |
| notification-service | `order.confirmed` | Kafka | Envoyer le courriel de confirmation |

Tous les appels Feign sont protégés par un circuit breaker (voir [Résilience](#résilience)).

## Passage d'une commande : la saga de paiement

Passer une commande touche cinq services, chacun avec sa base. Une transaction distribuée n'étant ni possible ni souhaitable, la commande suit une **saga orchestrée par l'order-service** : chaque étape est une transaction locale, et chaque échec déclenche une compensation. Le raisonnement et les alternatives écartées sont décrits dans l'[ADR 0001](docs/adr/0001-saga-orchestration.md).

1. Le client appelle `POST /api/orders`. Un panier vide est refusé (422).
2. La commande est enregistrée avec le statut `PAYMENT_PENDING`, puis le stock de tout le panier est **réservé** en un appel, tout ou rien. S'il manque un produit, la commande passe `CANCELLED` et le client reçoit 409.
3. Le client paie : `POST /api/payments`. Le paiement est unique par commande.
4. Le payment-service publie le résultat sur `payment.completed`.
5. L'order-service décide : `CONFIRMED` ou `CANCELLED`, publié **après commit** sur `order.confirmed` ou `order.cancelled`.
6. L'inventory-service valide le stock réservé ou le libère. Le cart-service vide le panier et le notification-service envoie le courriel, uniquement sur `order.confirmed` : un paiement refusé garde le panier pour que le client réessaie.
7. Une commande restée non payée **expire après 15 minutes** : elle est annulée et son stock libéré.

Choix clés :

- **Réservation atomique.** Chaque réservation est une mise à jour conditionnelle (`UPDATE … WHERE quantity - reserved >= :q`) : pas de lecture puis écriture, donc pas de survente. Les produits sont traités dans l'ordre de leur identifiant pour éviter les interblocages.
- **Réservation synchrone, décision asynchrone.** Le client doit savoir tout de suite s'il manque du stock ; la décision, elle, intéresse trois services qui réagissent chacun à leur rythme.
- **Idempotence partout.** Kafka livre « au moins une fois » : une commande déjà décidée ignore un second `payment.completed`, seules les lignes encore réservées sont validées ou libérées, une notification n'est envoyée qu'une fois, et un second paiement pour la même commande est refusé (409). Côté Stripe, une clé d'idempotence par commande empêche un double débit.

Le script [`scripts/saga-e2e.ps1`](scripts/saga-e2e.ps1) vérifie les deux scénarios de bout en bout, à travers la Gateway et avec un vrai token Keycloak : paiement accepté (commande confirmée, stock débité, panier vidé) et paiement refusé (commande annulée, stock libéré, panier conservé).

## Résilience

Chaque appel Feign passe par un **circuit breaker Resilience4j** (fenêtre de 10 appels, ouverture à 50 % d'échecs, 10 s en position ouverte). Quand un service dépendant tombe :

- l'appelant ne reste pas bloqué : une fois le circuit ouvert, l'échec est immédiat ;
- aucune réponse n'est inventée : l'échec devient une réponse **503** explicite qui nomme le service en panne ;
- une réponse 4xx (produit inconnu, par exemple) reste une réponse métier et ne compte pas comme une panne.

Côté Kafka, un consommateur en échec retente le message avant de l'abandonner et de le journaliser. Le paiement distingue aussi un **refus** (réponse métier) d'une **panne du prestataire** (erreur technique).

L'état des circuits est visible sur `/actuator/circuitbreakers` et dans `/actuator/health`. Le détail de la configuration et la marche à suivre pour l'ajouter à un service sont dans [`docs/circuit-breaker.md`](docs/circuit-breaker.md).

## IA : le catalogue exposé en MCP

Le product-service est aussi un **serveur MCP** (Model Context Protocol), construit avec **Spring AI**. Un assistant IA compatible (Claude, GitHub Copilot…) peut interroger le catalogue en langage naturel : « quels écouteurs la boutique vend à moins de 300 $ ? ».

| Outil | Rôle |
|---|---|
| `getProduct` | Détail d'un produit à partir de son identifiant |
| `searchProducts` | Recherche par mot-clé dans le nom ou la description, avec un prix maximum facultatif |

Choix de conception :

- **Une porte d'entrée dédiée à l'IA.** `ProductTools` joue pour l'IA le rôle que `ProductController` joue pour HTTP : aucune logique, tout est délégué au `ProductService`.
- **Moindre privilège.** Seules des opérations de lecture sont exposées ; la création de produit n'est pas accessible à l'IA.
- **Descriptions écrites pour le modèle.** Chaque outil précise ce qu'il fait, ce qu'il renvoie et quand l'utiliser.

Le serveur écoute sur `http://localhost:8083/mcp` (protocole Streamable HTTP). Le fichier [`.mcp.json`](.mcp.json) le déclare pour les clients MCP du projet. Vérifié avec MCP Inspector, Claude Code et GitHub Copilot.

## Stack technique

- Java 21, Spring Boot 4.1, Spring Cloud 2025.1 (Gateway Server MVC, OpenFeign, Circuit Breaker Resilience4j)
- Spring Security (OAuth2 Resource Server), Keycloak 26 (OAuth2, OpenID Connect)
- Spring Data JPA (Hibernate 7), Spring Data MongoDB, Spring Data Redis
- Apache Kafka 4 (mode KRaft) avec Spring Kafka
- PostgreSQL 17, MongoDB 7, Redis 7
- Spring AI 2.0 (serveur MCP)
- Stripe (prestataire de paiement, activable par profil)
- springdoc-openapi pour la documentation des API
- JUnit 5, Mockito, AssertJ, Testcontainers, REST Assured
- Maven multi-module, Docker, Docker Compose, Kubernetes (kind, Kustomize), GitHub Actions, GitHub Container Registry
- Mailpit pour capturer les courriels en développement

## Démarrage local

### Prérequis

- JDK 21
- Docker Desktop (ou Docker Engine avec le plugin Compose)
- Aucune installation de Maven n'est nécessaire : le wrapper `mvnw` est fourni.

### 1. Démarrer l'infrastructure

```bash
docker compose up -d
docker compose ps
```

Le fichier `docker-compose.yml` démarre quatre instances PostgreSQL, deux MongoDB, Redis, Kafka, Mailpit, ainsi que Keycloak et sa base dédiée. Les identifiants par défaut (`root` / `password`) peuvent être surchargés dans un fichier `.env` créé à partir de `.env.example`.

| Conteneur | Port hôte |
|---|---|
| PostgreSQL order / inventory / customer / payment | 5433 / 5434 / 5435 / 5436 |
| MongoDB product / notification | 27017 / 27018 |
| Redis | 6379 |
| Kafka | 9092 (29092 pour les pods Kubernetes) |
| Mailpit (SMTP / interface web) | 1025 / 8025 |
| Keycloak (console d'administration) | 8180 |

### 2. Compiler

```bash
./mvnw clean install -DskipTests
```

### 3. Lancer les services

Depuis l'IDE (une configuration d'exécution par classe `*Application`), ou en ligne de commande, un terminal par service :

```bash
./mvnw -pl api-gateway spring-boot:run
./mvnw -pl product-service spring-boot:run
./mvnw -pl inventory-service spring-boot:run
./mvnw -pl customer-service spring-boot:run
./mvnw -pl cart-service spring-boot:run
./mvnw -pl order-service spring-boot:run
./mvnw -pl notification-service spring-boot:run
./mvnw -pl payment-service spring-boot:run
```

Le profil `dev` est actif par défaut. Il alimente le catalogue avec cinq produits (`PRD-0001` à `PRD-0005`) et l'inventaire avec les stocks correspondants. Pour le désactiver : `SPRING_PROFILES_ACTIVE=prod`.

Par défaut, le payment-service utilise un **prestataire simulé** : `pm_card_declined` est refusé, `pm_provider_down` simule une panne du prestataire, un montant supérieur à 1000 est refusé, tout le reste est accepté. Pour payer avec Stripe en mode test : profil `stripe` et variable `STRIPE_SECRET_KEY`.

Toute la configuration réseau passe par des variables d'environnement avec une valeur par défaut adaptée au poste local (`DB_HOST`, `KAFKA_BOOTSTRAP_SERVERS`, `PRODUCT_SERVICE_URL`, etc.) : les mêmes images tournent en local et dans Kubernetes sans modification du code.

### Documentation des API

Chaque service expose sa documentation OpenAPI sur `http://localhost:<port>/swagger-ui.html`, par exemple http://localhost:8081/swagger-ui.html pour l'order-service.

Swagger UI appelle le service directement, sur son propre port : ces requêtes ne passent pas par l'API Gateway et ne sont donc soumises à aucun contrôle d'accès. Swagger sert à explorer et tester le fonctionnel d'un service ; les règles de sécurité se testent en appelant la Gateway (voir [API Gateway](#api-gateway)).

## Scénario de test

Le parcours complet, saga de paiement comprise, est automatisé : avec l'infrastructure et tous les services démarrés,

```powershell
./scripts/saga-e2e.ps1
```

Le fichier [`docs/api-requests.http`](docs/api-requests.http) contient aussi des requêtes exécutables directement depuis IntelliJ IDEA.

Après un paiement accepté : la commande est `CONFIRMED`, le stock est débité, le panier est vide et le courriel de confirmation est visible dans Mailpit sur http://localhost:8025.

## Identité et accès

Keycloak est le fournisseur d'identité de la plateforme (OAuth2 / OpenID Connect). Il authentifie les utilisateurs et émet des access tokens JWT signés ; les services ne stockent aucun mot de passe et se contentent de valider ces tokens avec la clé publique de Keycloak.

Au démarrage, Keycloak importe le realm `ecommerce` décrit dans [`keycloak/realm-ecommerce.json`](keycloak/realm-ecommerce.json) :

| Élément | Valeur |
|---|---|
| Realm | `ecommerce` |
| Rôles | `CUSTOMER` (attribué par défaut à tout nouvel utilisateur), `ADMIN` |
| Client `ecommerce-frontend` | application web, flux *Authorization Code* avec PKCE |
| Client `ecommerce-dev-cli` | tests locaux uniquement, autorise le *password grant* |
| Utilisateurs de test | `jane.doe@example.com` (CUSTOMER), `admin@example.com` (ADMIN), mot de passe `password` |

Obtenir un token en local :

```bash
curl -s -X POST http://localhost:8180/realms/ecommerce/protocol/openid-connect/token \
     -d grant_type=password -d client_id=ecommerce-dev-cli \
     -d username=jane.doe@example.com -d password=password
```

L'émetteur des tokens est fixé à `http://localhost:8180/realms/ecommerce`. Un token est valable cinq minutes.

L'import n'a lieu qu'à la création du realm : si le realm `ecommerce` existe déjà dans la base de Keycloak, le fichier est ignoré. Pour repartir du fichier, supprimer le volume de Keycloak (`docker compose down` puis `docker volume rm ecommerce_pgdata-keycloak`).

### API Gateway

Les clients n'appellent que l'API Gateway (Spring Cloud Gateway, port 8080). Elle joue le rôle de *resource server* : elle vérifie la signature, l'expiration et l'émetteur de chaque token avec les clés publiques de Keycloak, applique les règles d'accès, puis transmet la requête au service concerné en conservant l'en-tête `Authorization`. L'adresse des clés de signature est configurable (`KEYCLOAK_JWK_SET_URI`), ce qui permet de joindre Keycloak par une autre adresse depuis Kubernetes.

| Requête | Accès |
|---|---|
| `GET /api/products/**` | public |
| `POST`/`PUT`/`DELETE /api/products/**`, `PUT /api/inventory/**`, `GET /api/customers` | rôle `ADMIN` |
| endpoints de disponibilité et de réservation du stock | refusés : appels internes entre services uniquement |
| `/error` | public, pour que le client reçoive le vrai statut d'erreur (502, 503...) et non un 401 |
| toute autre route, dont `/api/orders` et `/api/payments` | utilisateur authentifié |

Les rôles Keycloak (claim `realm_access.roles`) sont convertis en autorités Spring Security `ROLE_*` par `KeycloakRealmRoleConverter`.

Résultats attendus, vérifiés de bout en bout :

| Requête | Identité | Statut |
|---|---|---|
| `GET /api/products` | aucune | 200 |
| `GET /api/carts/1` | aucune | 401 |
| `GET /api/carts/1` | Jane (CUSTOMER) | 200 |
| `GET /api/customers` | Jane (CUSTOMER) | 403 |
| `GET /api/customers` | admin (ADMIN) | 200 |
| `POST /api/products` | Jane (CUSTOMER) | 403 |
| `POST /api/inventory/availability` | admin (ADMIN) | 403 |
| `GET /api/carts/1` | token à la signature modifiée | 401 |

## CI/CD et Kubernetes

### Intégration continue

`main` est protégée : rien n'y arrive sans pull request et sans CI verte. Le workflow [`ci.yml`](.github/workflows/ci.yml) compile et teste **chaque service dans un job parallèle** sur chaque pull request et chaque push sur `main`.

### Livraison continue

Le workflow [`release.yml`](.github/workflows/release.yml) publie, à chaque fusion sur `main`, les huit images Docker sur **GitHub Container Registry** (`ghcr.io/zepe237/ecommerce-<service>`), avec un tag immuable `sha-<commit>` et le tag `latest`. Une seule image de base sert tous les services (`Dockerfile` paramétré par module).

### Déploiement Kubernetes

Les manifestes sont dans [`k8s/`](k8s/), organisés avec **Kustomize** : une base commune (`k8s/base`) et un overlay `release` qui utilise les images publiées. Chaque service expose des **sondes de santé Actuator** (liveness et readiness). En local, la plateforme tourne dans un cluster **kind** ; l'infrastructure (bases, Kafka, Keycloak) reste dans Docker Compose.

| Script | Rôle |
|---|---|
| [`scripts/k8s-up.ps1`](scripts/k8s-up.ps1) | Construit les images localement, les charge dans le cluster kind et déploie |
| [`scripts/k8s-release.ps1`](scripts/k8s-release.ps1) | Déploie une version publiée : `-Tag sha-1a2b3c4` ; retour arrière en relançant avec le tag précédent |

Prérequis : Docker Desktop, `kind` et `kubectl`. La plateforme est ensuite joignable sur http://localhost:8080.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| La Gateway ne démarre pas : port 8080 déjà utilisé | Un autre programme écoute sur 8080 (sous Windows, souvent Apache `httpd.exe`) | `netstat -ano \| findstr :8080` pour trouver le processus, l'arrêter, ou lancer la Gateway avec `SERVER_PORT=8090` |
| `spring-boot:run` à la racine : *Unable to find a suitable main class* | La commande est lancée sur le POM parent | Cibler un module : `./mvnw -pl api-gateway spring-boot:run` |
| La Gateway répond 500 sur une route | Le service de destination n'est pas démarré | Démarrer le service concerné (voir le tableau des ports) |
| Un service répond 503 | Un service qu'il appelle est arrêté et le circuit breaker est ouvert | Démarrer le service nommé dans la réponse, attendre 10 s |
| Keycloak refuse le token : *Account is not fully set up* | L'utilisateur a une action requise, par exemple un mot de passe créé avec l'option *Temporary* | Dans la console Keycloak, fiche de l'utilisateur, vider *Required user actions* ; décocher *Temporary* lors de la saisie d'un mot de passe |
| Keycloak refuse le token : *Invalid user credentials* | Utilisateur absent ou mot de passe différent | Vérifier l'utilisateur dans le realm `ecommerce` ; le fichier du realm n'est réimporté que sur une base vide |
| Conflit de port au `docker compose up` | Des conteneurs d'un ancien projet occupent les mêmes ports | `docker ps` puis arrêter les conteneurs concernés |

## Conventions

**Routes.** Toutes les API sont exposées sous `/api/**`, au pluriel (`/api/orders`, `/api/payments`).

**Erreurs.** Les erreurs suivent le format standard *Problem Details* (RFC 9457) :

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Insufficient stock for products [PRD-0003]",
  "instance": "/api/orders",
  "unavailableProductIds": ["PRD-0003"]
}
```

| Situation | Statut |
|---|---|
| Données invalides | 400 |
| Ressource introuvable | 404 |
| Stock insuffisant, e-mail déjà utilisé, commande déjà payée | 409 |
| Panier vide au moment de la commande | 422 |
| Service dépendant ou prestataire de paiement indisponible | 503 |

**Identifiants.** Les produits sont identifiés par une chaîne (identifiant MongoDB), partout où ils apparaissent. Les clients, les commandes et les paiements ont un identifiant numérique généré par PostgreSQL.

**Contrats entre services.** Aucun service n'importe les classes d'un autre. Chaque client Feign et chaque consommateur Kafka déclare sa propre copie du contrat, limitée aux champs qu'il utilise. Les champs inconnus sont ignorés à la désérialisation, ce qui permet de faire évoluer un producteur sans casser ses consommateurs.

**Consommateurs Kafka.** Chaque consommateur est idempotent. En cas d'échec, un message est retenté trois fois à cinq secondes d'intervalle avant d'être abandonné et journalisé. Les événements de décision sont publiés après le commit de la transaction : un rollback n'annonce jamais rien de faux.

**Git.** Une branche et une pull request par fonctionnalité, messages au format *Conventional Commits*, fusion en squash. Les décisions d'architecture structurantes sont consignées dans [`docs/adr/`](docs/adr/).

**Organisation du code.** Chaque service suit la même structure de packages :

```
com.feusap.ecommerce.<service>
├── client        clients Feign, leurs DTO et leurs fallback factories
├── config        configuration Spring
├── controller    endpoints REST
├── domain        entités et documents persistés
├── dto           contrats d'entrée et de sortie des API
├── exception     exceptions métier et traduction en réponses HTTP
├── mapper        conversions entre domaine et DTO
├── messaging     événements, producteurs et consommateurs Kafka
├── repository    accès aux données
└── service       logique métier
```

Les entités ne sont jamais exposées directement par les contrôleurs. Elles protègent leurs invariants : pas de setters publics, modifications par des méthodes métier (`Order.confirm()`, `Cart.addItem()`, `InventoryItem.updateQuantity()`).

## Tests

```bash
./mvnw verify
```

| Niveau | Outils | Exemple |
|---|---|---|
| Unitaire | JUnit 5, Mockito, AssertJ | `OrderServiceTest`, `InventoryServiceTest`, `CartServiceTest`, `*FallbackFactoryTest` |
| Couche web | `@WebMvcTest`, MockMvc | `ProductControllerTest` |
| Intégration | `@SpringBootTest`, Testcontainers, REST Assured | `ProductApiIntegrationTest` |
| Bout en bout | PowerShell, à travers la Gateway | `scripts/saga-e2e.ps1` |

Les tests d'intégration démarrent de vraies instances PostgreSQL, MongoDB, Redis et Kafka avec Testcontainers : Docker doit être lancé.

## Structure du dépôt

```
.
├── pom.xml                   POM parent : versions, BOM Spring Cloud et Spring AI, plugins communs
├── Dockerfile                image unique, paramétrée par module
├── docker-compose.yml        infrastructure locale
├── .mcp.json                 déclaration du serveur MCP pour les clients IA
├── .github/workflows/        ci.yml (tests), release.yml (images)
├── keycloak/
│   └── realm-ecommerce.json  realm importé au démarrage de Keycloak
├── k8s/                      manifestes Kubernetes (base + overlays, Kustomize), config kind
├── scripts/                  déploiement kind et test de bout en bout de la saga
├── docs/
│   ├── adr/                  décisions d'architecture
│   ├── circuit-breaker.md
│   ├── architecture.png
│   └── api-requests.http
├── api-gateway/
├── product-service/
├── inventory-service/
├── cart-service/
├── order-service/
├── customer-service/
├── notification-service/
└── payment-service/
```

## Limites connues et feuille de route

Le parcours de commande et de paiement fonctionne de bout en bout. Les limites suivantes sont identifiées, avec la solution retenue :

- **Fiabilité de la publication.** Si Kafka est indisponible au moment de publier une décision, l'événement est perdu (le stock reste réservé). → *Transactional Outbox*.
- **Course paiement / expiration.** Si une commande expire pendant que le client est débité, elle reste annulée mais payée. → Remboursement automatique sur un `payment.completed` réussi pour une commande déjà annulée.
- **Concurrence sur la commande.** Deux décisions simultanées peuvent se croiser. → Verrou optimiste (`@Version`) ou mise à jour conditionnelle sur le statut.
- **Messages en échec.** Un message qui échoue après ses relances est seulement journalisé. → *Dead letter topic*.
- **Sécurité.** Restent la validation des tokens dans chaque service (défense en profondeur), la lecture de l'identité du client dans le token au lieu du `customerId` transmis dans la requête, et l'authentification de l'endpoint MCP avant toute exposition.
- **Recherche du catalogue.** La recherche MCP filtre en mémoire, suffisant pour un petit catalogue. → Requête MongoDB pour un gros volume.
- **Migrations de schéma.** Flyway à la place de `ddl-auto=update`.
- **Synchronisation catalogue et inventaire.** Un événement `product.created` pour créer automatiquement la ligne de stock d'un nouveau produit.
- **Observabilité.** Les sondes Actuator sont en place ; restent les traces distribuées et les métriques.

## Auteur

Vadel Tsague — [LinkedIn](https://www.linkedin.com/in/vadel-tsague) · [GitHub](https://github.com/Zepe237)
