# docker-compose-lab

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/docker-compose-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/docker-compose-lab/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Local observability stack managed via **Docker Compose**: **Prometheus**, **Grafana**, **Loki**, **Promtail**, **Alertmanager**, and **Node Exporter**.

## Highlights

- **Focused - codebase** — structured around `alertmanager/ (alertmanager.yml)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CFG[Templates & Variables] --> TOOL[IaC / Validation CLI]
    TOOL --> INFRA[Target Environment]
```

## Project layout

```text
alertmanager/ (alertmanager.yml)
docker-compose.yml
grafana/ (provisioning)
loki/ (loki-config.yaml)
prometheus/ (alerts.yml, prometheus.yml)
promtail/ (promtail-config.yaml)
```

## Quick start

```bash
docker compose up -d
```

### Docker Compose

```bash
docker compose up --build
```

## Testing

```bash
docker compose config -q
```

## License

[MIT](LICENSE)
