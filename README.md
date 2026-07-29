# Wazuh SIEM on Docker

[![Wazuh](https://img.shields.io/badge/Wazuh-4.14.6-00A9E0?style=flat-square&logo=wazuh&logoColor=white)](https://documentation.wazuh.com/current/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.linux.org/)
[![License](https://img.shields.io/badge/License-GPLv2-blue?style=flat-square)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)

Production-style **Wazuh SIEM** stack for **Linux** environments, packaged with Docker Compose.

This repository deploys the core Wazuh single-node architecture — **Manager**, **Indexer**, and **Dashboard** — using official images (`wazuh/wazuh-manager`, `wazuh/wazuh-indexer`, `wazuh/wazuh-dashboard`) at version **4.14.6** (latest stable release on the official [wazuh-docker](https://github.com/wazuh/wazuh-docker) project as of July 2026).

> Supersedes the older empty placeholder repo [`wazuh-iam-docker-compose`](https://github.com/GahCloud/wazuh-iam-docker-compose). Focus is a clean Linux SIEM stack, not IAM-specific tooling.

---

## Architecture

```mermaid
flowchart LR
  subgraph Host["Linux Host"]
    subgraph Stack["Docker Compose — wazuh network"]
      AG["Wazuh Agents<br/>(endpoints)"] -->|1514/tcp · 1515/tcp| M["wazuh.manager<br/>Manager + Filebeat"]
      M -->|HTTPS 9200| I["wazuh.indexer<br/>OpenSearch"]
      D["wazuh.dashboard<br/>UI :443→5601"] -->|API 55000| M
      D -->|HTTPS 9200| I
    end
  end
  U["Analyst / Admin"] -->|HTTPS| D
```

| Component | Image | Role |
|-----------|-------|------|
| **Manager** | `wazuh/wazuh-manager:4.14.6` | Agent enrollment, analysis engine, Filebeat shipping, REST API |
| **Indexer** | `wazuh/wazuh-indexer:4.14.6` | OpenSearch-based storage and search for alerts/events |
| **Dashboard** | `wazuh/wazuh-dashboard:4.14.6` | Web UI for detection, compliance, and vulnerability views |

Agents run on monitored Linux (or other) hosts and are **not** required inside this Compose file for the central stack.

---

## Folder structure

```text
wazuh-docker/
├── docker-compose.yml          # Manager + Indexer + Dashboard
├── generate-certs.yml          # One-shot TLS certificate generator
├── .env.example                # Demo env vars (copy to .env)
├── .gitignore
├── README.md
└── configs/
    ├── certs.yml               # Node map for cert generator
    ├── certs/                  # Generated PEMs (gitignored)
    ├── wazuh_manager/
    │   └── ossec.conf
    ├── wazuh_indexer/
    │   ├── opensearch.yml
    │   └── internal_users.yml
    └── wazuh_dashboard/
        ├── opensearch_dashboards.yml
        └── wazuh.yml
```

---

## Ports

| Port | Protocol | Service |
|------|----------|---------|
| **443** | TCP | Dashboard (HTTPS → container 5601) |
| **9200** | TCP | Indexer API (HTTPS) |
| **55000** | TCP | Wazuh Manager API |
| **1514** | TCP | Agent events (secure) |
| **1515** | TCP | Agent enrollment |
| **514** | UDP | Syslog (optional) |

Override published ports via `.env` (`DASHBOARD_PORT`, `INDEXER_PORT`, etc.).

---

## Deploy on Linux

### Requirements

- 64-bit Linux (Ubuntu 22.04/24.04, RHEL/CentOS Stream, Amazon Linux, etc.)
- Docker Engine + Docker Compose v2
- ~4 GB RAM minimum (8 GB+ recommended)
- Open ports listed above (or remapped)

### 1. Host tuning (required for Indexer)

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

### 2. Clone and configure

```bash
git clone https://github.com/GahCloud/wazuh-docker.git
cd wazuh-docker
cp .env.example .env
# Edit .env if you need custom ports or passwords (see Security notes)
```

### 3. Generate TLS certificates

```bash
docker compose -f generate-certs.yml run --rm generator
```

Certificates are written under `configs/certs/` (ignored by Git).

### 4. Start the stack

```bash
docker compose up -d
docker compose ps
```

First boot can take a few minutes while the indexer initializes security indices.

### 5. Open the Dashboard

- URL: `https://<linux-host-ip>/` (or the host mapped to `DASHBOARD_PORT`)
- Default demo user: `admin` / `SecretPassword`

Accept the self-signed certificate warning in the browser.

### 6. Stop / reset

```bash
docker compose down          # keep volumes
docker compose down -v       # destroy data volumes (lab reset)
```

---

## Enrolling a Linux agent (optional)

On a monitored host, install a Wazuh agent pointing at the manager:

```bash
# Example — set WAZUH_MANAGER to the Docker host IP
export WAZUH_MANAGER="<manager-host-ip>"
# Follow: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html
```

Enrollment uses port **1515**; event forwarding uses **1514**.

---

## Security notes

- `.env.example` contains **well-known demo passwords** aligned with official Wazuh Docker samples.
- Never commit `.env` or `configs/certs/*.pem`.
- Before exposing the stack beyond a lab network, rotate indexer/dashboard/API passwords and regenerate OpenSearch bcrypt hashes (`internal_users.yml`).
- Prefer binding ports to a private interface or placing the host behind a firewall.

---

## References

- [Wazuh Docker deployment docs](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Official wazuh-docker repository](https://github.com/wazuh/wazuh-docker) (tag `v4.14.6`)
- [Wazuh agent installation](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)

---

## License

Wazuh components are licensed under **GPLv2**. This portfolio compose layout is provided as-is for learning and demonstration on Linux.
