# docker-compose-lab

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/docker-compose-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/docker-compose-lab/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Локальний стек спостережуваності на **Docker Compose**: **Prometheus**, **Grafana**, **Loki**, **Promtail**, **Alertmanager** та **Node Exporter**.

## Ключові особливості

- **Чітка структура на -** — основні компоненти зосереджені в `alertmanager/ (alertmanager.yml)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CFG[Шаблони та змінні] --> TOOL[IaC / Валідація CLI]
    TOOL --> INFRA[Цільове середовище]
```

## Структура проєкту

```text
alertmanager/ (alertmanager.yml)
docker-compose.yml
grafana/ (provisioning)
loki/ (loki-config.yaml)
prometheus/ (alerts.yml, prometheus.yml)
promtail/ (promtail-config.yaml)
```

## Швидкий старт

```bash
docker compose up -d
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування

```bash
docker compose config -q
```

## Ліцензія

[MIT](LICENSE)
