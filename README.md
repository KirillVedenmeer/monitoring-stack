# Monitoring Stack (Prometheus + Grafana)

Этот проект поднимает систему мониторинга с помощью Docker

## Стек

- Prometheus
- Grafana
- Docker Compose

## Что делает проект

- Prometheus собирает метрики
- Grafana отображает метрики
- всё запускается через docker compose

## Структура

```text
monitoring-stack
├── docker-compose.yml
├── prometheus
│   └── prometheus.yml
└── grafana
```

## Запуск

```bash
docker compose up -d
```

## Доступ

Prometheus:
```
http://localhost:9090
```

Grafana:
```
http://localhost:3000
```

логин / пароль:
```
admin / admin
```

