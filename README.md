# docker-compose-lab

[English](README.md) · [Українська](README.uk.md)

> Complete, ready-to-run self-hosted **Observability Stack** with Prometheus, Grafana, Loki, Promtail, Node Exporter, and Alertmanager in **Docker Compose**.

[![Docker Compose](https://img.shields.io/badge/Docker_Compose-v2-2496ED?style=flat-square&logo=docker)](https://docker.com)
[![Prometheus](https://img.shields.io/badge/Metrics-Prometheus-E6522C?style=flat-square&logo=prometheus)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Dashboard-Grafana-F46800?style=flat-square&logo=grafana)](https://grafana.com)
[![Loki](https://img.shields.io/badge/Logs-Loki-FF6600?style=flat-square)](https://grafana.com/oss/loki/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

`#observability` `#prometheus` `#grafana` `#loki` `#alertmanager` `#docker-compose` `#devops` `#monitoring`

---

## Included Services

| Service | Port | Description |
|---------|------|-------------|
| **Grafana** | `3000` | Pre-provisioned dashboards with Prometheus & Loki datasources (Credentials: `admin`/`admin`). |
| **Prometheus** | `9090` | Metrics scraping engine with preconfigured host alert rules. |
| **Loki** | `3100` | High-efficiency log aggregation engine. |
| **Promtail** | `9080` | Local system log collector shipping logs to Loki. |
| **Alertmanager** | `9093` | Alert routing, grouping, and webhook dispatching. |
| **Node Exporter** | `9100` | Linux host hardware and OS metric collector. |

## Quick Start

```bash
# 1. Start the entire observability stack
docker compose up -d

# 2. View running containers
docker compose ps
```

Navigate to:
- **Grafana UI:** `http://localhost:3000`
- **Prometheus UI:** `http://localhost:9090`
- **Alertmanager:** `http://localhost:9093`
