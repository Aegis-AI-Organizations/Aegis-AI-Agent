# 🦀 Host Agent Architecture: The Collection Sensor

The **Aegis AI Agent** is the platform's on-site collection sensor. Written in
**Rust** (Tokio async runtime), it is deployed inside a customer environment,
discovers the local topology, and streams telemetry outbound to the Aegis Core
over HTTPS to the API Gateway, with presigned uploads to object storage.

---

## 🏗️ Core Design Principles

The Agent is built for **minimal footprint**, **reliability**, and **safety**:

1. **Outbound platform connection**: Registration, heartbeats and upload-link
   requests go to the Gateway. A separate local HTTP server provides health and
   manual-scan endpoints; keep its default loopback binding.
2. **Deployment-dependent privileges**: The Linux service uses a dedicated user;
   the installer can add Docker-group membership. The Helm chart uses host
   namespaces and the Docker socket. Neither deployment is inherently zero-privilege.
3. **Redaction at the source**: `redaction/` provides sensitive-value filtering;
   verify coverage for the actual payloads before collecting customer data.

---

## 🔐 Security Model

- **HTTPS and bearer credentials**: `client.rs` uses a rustls-backed HTTP client.
  It does not configure a client certificate for mutual TLS. Do not confuse this
  channel with the separate Gateway-to-Brain mTLS connection.
- **Two credentials, two lifetimes**:

  | Credential        | Used for                     | Storage                                   |
  | ----------------- | --------------------------- | ---------------------------------------- |
   | Deployment token  | Registration of each agent   | `DEPLOYMENT_TOKEN` env, displayed once, valid until rotation/revocation |
  | Agent secret      | Subsequent Gateway requests   | Persisted locally (`.agent_secret` file)  |

  The deployment token format is `ag_<43+ URL-safe chars>`; only its hash is
  stored server-side and it is shown once in the Dashboard.
- **Constrained health endpoint**: an HTTP health server binds to
  `127.0.0.1:8081` by default (`HEALTH_BIND_ADDR` / `HEALTH_PORT` to override).
  Do not expose it publicly.

---

## 🌊 Runtime Flow

```mermaid
graph LR
    Target[Host inventory] --> Agent[Aegis Agent · Rust]
    Agent -- "HTTPS registration + heartbeat + upload link" --> Gateway[API Gateway]
    Agent -- "presigned PUT" --> Storage[Object storage]
    Gateway --> Brain[Brain Orchestrator]
    Agent -- "UPLOAD_COMPLETE + object key" --> Gateway
    Brain -- "Temporal workflow" --> Ingest[Ingest Worker]
    Ingest -- "download" --> Storage
    Ingest --> Stores[(ClickHouse and Neo4j)]
```

1. **Register** once with the company deployment token; receive and persist an
   `agent_id` + `agent_secret`.
2. **Discover** host, process, container and Kubernetes topology
   (`discovery.rs`, `extractor/`) where permissions allow.
3. **Upload** topology through a presigned URL; send authenticated HTTPS heartbeats.
4. **Expose** a loopback HTTP server for health and manual topology scans.

After uploading topology, the agent sends `UPLOAD_COMPLETE` with the returned object key; Brain then starts ingestion. Presigned PUTs do not use the runtime secret. Rejected runtime credentials can cause re-registration.

Discovery also inspects database schemas through active PostgreSQL/MySQL connections and may export selected images using `docker save`. Image archives are exported before topology redaction; set `AEGIS_EXPORT_LOCAL_IMAGES=false` to disable attempted exports. Review collection permissions and actual payloads, not only the presence of redaction modules.

---

## 🧩 Module Map

| Module          | Responsibility                                        |
| --------------- | -------------------------------------------------- |
| `client.rs`     | HTTPS Gateway requests and presigned object-store uploads |
| `discovery.rs`  | Host / container / Kubernetes inventory              |
| `extractor/`    | Turns raw system state into structured records       |
| `redaction/`    | Topology filtering; coverage must be verified for actual payloads |
| `database.rs`   | Active database discovery and schema introspection |
| `config.rs`     | Environment configuration and local credential persistence |
| `health.rs`     | Local HTTP health with an Ingest dependency probe |
| `server.rs`     | Local admin surface (health, manual topology scan)   |

---

## ⚙️ Configuration

| Variable                     | Required          | Description                                      |
| ---------------------------- | ----------------- | --------------------------------------------- |
| `GATEWAY_URL`                | No                | Aegis Core endpoint. Defaults to `https://api.aegis-ai.fr`. |
| `DEPLOYMENT_TOKEN`           | Yes for first run | Company registration token, reusable until rotation/revocation. |
| `AGENT_NAME`                 | No                | Friendly name shown in the Dashboard.          |
| `AGENT_ALLOW_HTTP`           | Local only        | `true` enables plain HTTP for local dev.        |
| `AGENT_SECRET_FILE_OVERRIDE` | No                | Custom path for the persisted credentials.      |
| `HEALTH_BIND_ADDR`           | No                | Health endpoint bind address (default `127.0.0.1`). |
| `HEALTH_PORT`                | No                | Health endpoint port (default `8081`).          |

---

*Aegis AI Host Sensor Engineering — 2026*
