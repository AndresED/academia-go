# Proyecto 6 — Sistema Distribuido de Eventos

**Nivel:** ⭐⭐⭐⭐ | **Módulo:** 06 Cloud Native

Orquestación de 3+ servicios con eventos.

```mermaid
graph LR
    API[Order API] --> NATS[NATS JetStream]
    NATS --> Pay[Payment Svc]
    NATS --> Inv[Inventory Svc]
    NATS --> Notify[Notification Svc]
    Pay --> PG[(PostgreSQL)]
    Inv --> PG
```

- Docker Compose local
- Kubernetes manifests
- GitHub Actions CI/CD
- OpenTelemetry traces

**Siguiente:** [P7 SaaS Multi-Tenant](./proyecto-07-saas-multitenant/)
