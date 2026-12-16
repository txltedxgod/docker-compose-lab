# docker-compose-lab

[English](README.md) · [Українська](README.uk.md)

Local observability stack managed via **Docker Compose**: **Prometheus**, **Grafana**, **Loki**, **Promtail**, **Alertmanager**, and **Node Exporter**.

---

## Stack Services

| Service | Port | Config Path |
| :--- | :--- | :--- |
| Grafana | `3000` | `grafana/provisioning/` |
| Prometheus | `9090` | `prometheus/prometheus.yml`, `prometheus/alerts.yml` |
| Alertmanager | `9093` | `alertmanager/alertmanager.yml` |
| Loki | `3100` | `loki/loki-config.yaml` |
| Promtail | — | `promtail/promtail-config.yaml` |
| Node Exporter | `9100` | — |

## Quick Start

```bash
docker compose config -q
docker compose up -d
docker compose ps
```

Open Grafana at `http://localhost:3000` (pre-provisioned Prometheus & Loki datasources and `Observability Lab Overview` dashboard) and Prometheus at `http://localhost:9090`.

> **Note**: `alertmanager/alertmanager.yml` configures a sample webhook receiver (`http://localhost:5000/webhook`). Replace it with your actual webhook endpoint before enabling alerts.

## Stop & Clean Up

```bash
docker compose down -v
```

## License

[MIT](LICENSE)
