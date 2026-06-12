# Proyecto 3 — CRUD Órdenes (Clean Architecture)

**Nivel:** ⭐⭐⭐ | **Módulo:** 03 Clean Architecture

## Arquitectura hexagonal

```
internal/
├── domain/          # Entities, value objects, domain errors
├── application/     # Use cases (CreateOrder, GetOrder...)
├── ports/           # Interfaces (OrderRepository, PaymentGateway)
└── adapters/
    ├── http/        # Gin handlers
    ├── postgres/    # Repository impl
    └── memory/      # Test doubles
```

## Requerimientos

- Sistema de órdenes B2B marketplace
- Estados: draft → confirmed → shipped → delivered
- Clean Architecture estricta
- Testing ≥ 80% en domain/application
- Observabilidad: slog + request ID middleware

**Siguiente:** [P4 Microservicio](./proyecto-04-microservicio/)
