# Apico Collection Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0d9488?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-1d4ed8?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-ea580c?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

**Apico Collection Manager** is a robust, open‑source solution designed to help hobbyists, researchers, and professionals organize, catalog, and maintain large collections of artifacts, specimens, digital assets, or any items that benefit from systematic tracking. Built with extensibility, data integrity, and user‑friendliness in mind, the application provides a modern web interface, a powerful RESTful API, and flexible storage back‑ends, allowing you to tailor the system to the unique needs of your collection workflow.

---

## Overview

Collections come in many forms: museum specimens, botanical samples, photography archives, software components, 3D‑printed parts, and more. Managing such diverse data sets often involves juggling spreadsheets, paper logs, and ad‑hoc scripts—an approach that quickly becomes error‑prone and difficult to scale. Apico Collection Manager replaces this fragmented workflow with a single, cohesive platform that:

* Stores item metadata in a relational database with full ACID compliance.
* Supports custom attribute schemas so each collection can define the fields that matter most.
* Provides bulk import/export utilities for CSV, JSON, and XML, making migration painless.
* Offers role‑based access control (RBAC) to protect sensitive information while enabling collaboration.
* Generates printable labels, QR codes, and barcodes directly from the UI.
* Delivers a responsive, mobile‑friendly front‑end built with modern web standards.

Whether you are a small hobbyist cataloguing a personal library or a research institution tracking thousands of specimens, Apico Collection Manager scales from a single‑user SQLite database to a multi‑node PostgreSQL cluster behind a load balancer.

---

## Key Features

- **Dynamic Schema Designer** – Create, edit, and version attribute groups (e.g., “Botanical”, “Digital Media”) without touching code. Each attribute can be typed (text, number, date, enum, file, etc.) and validated with custom rules.
- **Multi‑Level RBAC** – Define roles such as *Viewer*, *Editor*, *Curator*, and *Administrator*. Permissions can be scoped to collections, attribute groups, or individual items.
- **Powerful Search & Filtering** – Full‑text search across all textual fields, combined with faceted filtering on numeric, date, and enum attributes. Results can be saved as named queries for repeated use.
- **Bulk Operations** – Import thousands of records via CSV/JSON, update attributes in bulk, or delete large sets using safe, transaction‑wrapped commands.
- **RESTful API & Webhooks** – Programmatic access to all CRUD operations, with optional OAuth2 or API‑key authentication. Webhooks can notify external systems on create, update, or delete events.
- **Label & Barcode Generation** – On‑demand PDF label creation with configurable templates. QR codes and 1D barcodes can encode item identifiers or custom data.
- **Audit Trail & Versioning** – Every change is recorded with user, timestamp, and diff. Optionally enable snapshot versioning to roll back an item to a previous state.
- **Extensible Plugin Architecture** – Write plugins in Python to add custom validation, integrate with external LIMS, or provide additional export formats.
- **Internationalization (i18n)** – UI strings are translatable, and the system supports Unicode data entry for global collections.
- **Docker‑Ready Deployment** – Official Docker images with multi‑stage builds, health‑checks, and environment‑variable configuration for rapid provisioning.

---

## Configuration

Apico Collection Manager follows the twelve‑factor app principles: configuration is externalized via environment variables or a YAML file. The following table outlines the most common settings.

| Variable / Key | Description | Default | Example |
|----------------|-------------|---------|---------|
| `APP_ENV` | Application runtime mode (`development`, `production`). | `development` | `production` |
| `APP_PORT` | HTTP port the server binds to. | `8080` | `80` |
| `DB_ENGINE` | Database backend (`sqlite`, `postgresql`). | `sqlite` | `postgresql` |
| `DB_URL` | Full connection URL for the chosen engine. | `sqlite:///data.db` | `postgresql://user:pass@db-host:5432/apico` |
| `SECRET_KEY` | Cryptographic secret for session signing and JWTs. **Must be set in production**. | *none* | `s3cr3tK3y!` |
| `ALLOWED_ORIGINS` | Comma‑separated list of CORS origins. | `*` | `https://mydomain.com,https://api.mydomain.com` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Email server credentials for password reset and notifications. | *none* | `mail.example.com`, `587`, `noreply@example.com`, `p@ssw0rd` |
| `LOG_LEVEL` | Logging verbosity (`DEBUG`, `INFO`, `WARN`, `ERROR`). | `INFO` | `DEBUG` |
| `PLUGIN_PATH` | Filesystem path where custom plugins are discovered. | `./plugins` | `/opt/apico/plugins` |
| `ENABLE_AUDIT` | Toggle audit trail persistence (`true`/`false`). | `true` | `false` |

### YAML Configuration File

If you prefer a file‑based approach, place a `config.yaml` in the working directory:

```yaml
app:
 env: production
 port: 80
 secret_key: "ReplaceWithStrongSecret"

database:
 engine: postgresql
 url: postgresql://apico_user:strongPass@db.internal:5432/apico_db

smtp:
 host: smtp.mailgun.org
 port: 587
 user: notifications@mydomain.com
 password: "SuperSecretPassword"

security:
 allowed_origins:
    - https://app.mydomain.com
    - https://api.mydomain.com

logging:
 level: INFO

plugins:
 path: /opt/apico/plugins
 enabled: true

audit:
 enabled: true
```

The application will automatically merge environment variables over YAML values, allowing you to keep secrets out of version control while still providing sensible defaults for local development.

---

## Usage Steps

Below is a step‑by‑step guide that walks you through installing, configuring, and running Apico Collection Manager for the first time. The instructions assume a Unix‑like environment (Linux/macOS) and a recent version of Docker.

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/Apico-Collection-Manager.git
cd Apico-Collection-Manager
```

### 2. Choose a Deployment Method

You have three primary options:

| Method | When to Use | Pros | Cons |
|--------|-------------|------|------|
| **Docker Compose** | Quick local development or small‑scale production. | One‑command startup, isolated dependencies. | Limited to single‑host. |
| **Kubernetes Helm Chart** | Scalable, cloud‑native deployments. | Auto‑scaling, rolling updates, secret management. | Requires a K8s cluster. |
| **Bare‑Metal / Virtualenv** | Legacy environments, custom OS packaging. | Full control over system packages. | More manual steps. |

#### Docker Compose (recommended for most users)

```bash
# Copy the example environment file and edit as needed
cp .env.example .env
nano .env # adjust DB settings, secret key, etc.

# Build and start the containers
docker compose up -d --build
```

The API will be reachable at `http://localhost:8080` (or the port you configured).

#### Kubernetes (Helm)

```bash
helm repo add apico https://charts.apico.io
helm install my-collection-manager apico/apico-collection-manager \
 --set image.tag=latest \
 --set env.APP_ENV=production \
 --set env.SECRET_KEY=$(openssl rand -hex 32)
```

Refer to `charts/README.md` for full Helm values documentation.

#### Bare‑Metal

```bash
# Create a Python virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Apply database migrations
alembic upgrade head

# Start the server
uvicorn apico.main:app --host 0.0.0.0 --port 8080
```

### 3. Initialise the Database

If you are using Docker Compose, the entrypoint script automatically runs migrations. For manual setups:

```bash
alembic upgrade head
```

You can also create a super‑admin user via the CLI:

```bash
python -m apico.cli create-admin \
 --username admin@example.com \
 --password StrongPassword123
```

### 4. Access the Web UI

Open a browser and navigate to `http://localhost:8080`. Log in with the admin credentials you just created. The first‑time login wizard will prompt you to:

1. **Define a Collection** – Give your collection a name, a short description, and optionally upload a logo.
2. **Create Attribute Groups** – Use the schema designer to add fields such as “Acquisition Date”, “Location”, “Condition”, or “File Reference”.
3. **Add Users & Roles** – Invite collaborators by email, assign them to roles, and set collection‑specific permissions.

### 5. Import Existing Data

Apico supports bulk import through the **Import** page (under *Admin → Data Management*). Choose the appropriate file format, map source columns to your attribute schema, and run a preview. After confirming the mapping, click **Import** to load the records.
