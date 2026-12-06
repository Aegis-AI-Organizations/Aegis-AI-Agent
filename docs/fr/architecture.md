# 🦀 Architecture de l'Agent Hôte : le capteur de collecte

L'**Agent Aegis AI** est le capteur de collecte sur site de la plateforme. Écrit
en **Rust** (runtime asynchrone Tokio), il est déployé dans l'environnement d'un
client, découvre la topologie locale et diffuse sa télémétrie en sortie vers le
Cœur Aegis en HTTPS via l'API Gateway, avec des uploads présignés vers le stockage objet.

---

## 🏗️ Principes de conception

L'Agent est conçu pour une **empreinte minimale**, la **fiabilité** et la
**sûreté** :

1. **Connexion sortante à la plateforme** : enregistrement, heartbeats et demandes
   d'URL d'upload passent par la Gateway. Un serveur HTTP local fournit santé et
   déclenchement de scan ; conservez son écoute sur la boucle locale.
2. **Privilèges selon le déploiement** : le service Linux utilise un compte dédié ;
   l'installeur peut l'ajouter au groupe Docker. Le chart Helm utilise des namespaces
   hôte et le socket Docker. Aucun de ces déploiements n'est intrinsèquement sans privilèges.
3. **Masquage à la source** : `redaction/` fournit des filtres de valeurs sensibles ;
   vérifiez leur couverture sur les payloads réels avant la collecte de données client.

---

## 🔐 Modèle de sécurité

- **HTTPS et identifiants bearer** : `client.rs` utilise un client HTTP avec
  rustls. Il ne configure pas de certificat client mTLS. Ce canal est distinct
  de la connexion mTLS entre Gateway et Brain.
- **Deux identifiants, deux durées de vie** :

  | Identifiant          | Sert à                        | Stockage                                  |
  | -------------------- | --------------------------- | --------------------------------------- |
   | Token de déploiement | Enregistrement de chaque agent | Variable `DEPLOYMENT_TOKEN`, affiché une fois, valide jusqu'à rotation/révocation |
  | Secret agent         | Requêtes Gateway suivantes    | Persisté localement (fichier `.agent_secret`) |

  Le format du token de déploiement est `ag_<43+ caractères URL-safe>` ; seul son
  hash est stocké côté serveur et il est affiché une seule fois dans le Dashboard.
- **Endpoint de santé contraint** : un serveur HTTP de santé écoute sur
  `127.0.0.1:8081` par défaut (`HEALTH_BIND_ADDR` / `HEALTH_PORT` pour changer).
  Ne pas l'exposer publiquement.

---

## 🌊 Flux d'exécution

```mermaid
graph LR
    Target[Inventaire hôte] --> Agent[Agent Aegis · Rust]
    Agent -- "HTTPS enregistrement + heartbeat + lien upload" --> Gateway[API Gateway]
    Agent -- "PUT présigné" --> Storage[Stockage objet]
    Gateway --> Brain[Orchestrateur Brain]
    Agent -- "UPLOAD_COMPLETE + clé objet" --> Gateway
    Brain -- "Workflow Temporal" --> Ingest[Worker Ingest]
    Ingest -- "téléchargement" --> Storage
    Ingest --> Stores[(ClickHouse et Neo4j)]
```

1. **Enregistrement** unique avec le token de déploiement de l'entreprise ;
   réception et persistance d'un `agent_id` + `agent_secret`.
2. **Découverte** de la topologie hôte, processus, conteneurs et Kubernetes
   (`discovery.rs`, `extractor/`) selon les permissions.
3. **Upload** de la topologie par URL présignée ; heartbeats HTTPS authentifiés.
4. **Exposition** d'un serveur HTTP local pour la santé et les scans manuels.

Après l'upload de topologie, l'agent envoie `UPLOAD_COMPLETE` avec la clé d'objet retournée ; Brain démarre ensuite l'ingestion. Le PUT présigné n'utilise pas le secret d'exécution. Des identifiants rejetés peuvent entraîner un réenregistrement.

La découverte inspecte également les schémas de bases via des connexions actives PostgreSQL/MySQL et peut exporter certaines images via `docker save`. Les archives sont exportées avant le masquage de topologie ; `AEGIS_EXPORT_LOCAL_IMAGES=false` désactive ces tentatives. Vérifiez permissions et payloads réels, pas uniquement la présence des modules de masquage.

---

## 🧩 Carte des modules

| Module          | Responsabilité                                       |
| --------------- | ------------------------------------------------- |
| `client.rs`     | Requêtes HTTPS Gateway et uploads présignés vers le stockage |
| `discovery.rs`  | Inventaire hôte / conteneurs / Kubernetes           |
| `extractor/`    | Transforme l'état système brut en enregistrements   |
| `redaction/`    | Filtrage de topologie ; couverture à vérifier sur les payloads réels |
| `database.rs`   | Découverte active et introspection de schémas de bases |
| `config.rs`     | Configuration et persistance locale des identifiants |
| `health.rs`     | Santé HTTP locale avec sonde de dépendance Ingest |
| `server.rs`     | Surface d'admin locale (santé, scan de topologie manuel) |

---

## ⚙️ Configuration

| Variable                     | Requis            | Description                                      |
| ---------------------------- | ----------------- | --------------------------------------------- |
| `GATEWAY_URL`                | Non               | Endpoint du Cœur Aegis. Défaut `https://api.aegis-ai.fr`. |
| `DEPLOYMENT_TOKEN`           | Oui au 1er lancement | Token d'entreprise, réutilisable jusqu'à rotation/révocation. |
| `AGENT_NAME`                 | Non               | Nom lisible affiché dans le Dashboard.          |
| `AGENT_ALLOW_HTTP`           | Local uniquement  | `true` active le HTTP simple pour le dev local. |
| `AGENT_SECRET_FILE_OVERRIDE` | Non               | Chemin personnalisé pour les identifiants persistés. |
| `HEALTH_BIND_ADDR`           | Non               | Adresse d'écoute de l'endpoint de santé (défaut `127.0.0.1`). |
| `HEALTH_PORT`                | Non               | Port de l'endpoint de santé (défaut `8081`).    |

---

*Ingénierie du capteur hôte Aegis AI — 2026*
