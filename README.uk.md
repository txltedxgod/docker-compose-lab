# docker-compose-lab

[English](README.md) · [Українська](README.uk.md)

Локальний стек спостережуваності на **Docker Compose**: **Prometheus**, **Grafana**, **Loki**, **Promtail**, **Alertmanager** та **Node Exporter**.

---

## Сервіси стеку

| Сервіс | Порт | Конфігурація |
| :--- | :--- | :--- |
| Grafana | `3000` | `grafana/provisioning/` |
| Prometheus | `9090` | `prometheus/prometheus.yml`, `prometheus/alerts.yml` |
| Alertmanager | `9093` | `alertmanager/alertmanager.yml` |
| Loki | `3100` | `loki/loki-config.yaml` |
| Promtail | — | `promtail/promtail-config.yaml` |
| Node Exporter | `9100` | — |

## Швидкий старт

```bash
docker compose config -q
docker compose up -d
docker compose ps
```

Відкрийте Grafana на `http://localhost:3000` (попередньо налаштовані джерела даних Prometheus і Loki та дашборд `Observability Lab Overview`) і Prometheus на `http://localhost:9090`.

> **Примітка**: У `alertmanager/alertmanager.yml` вказано тестовий webhook (`http://localhost:5000/webhook`). Замініть його на реальну адресу перед використанням алертів.

## Зупинка та очищення

```bash
docker compose down -v
```

## Ліцензія

[MIT](LICENSE)
