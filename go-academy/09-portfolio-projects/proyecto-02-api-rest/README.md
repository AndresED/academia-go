# Proyecto 2 — API REST de Usuarios

**Nivel:** ⭐⭐ Intermedio | **Módulo:** 02 Backend | **Duración:** 2 semanas

## Arquitectura

```mermaid
graph LR
    Client --> Gin[Gin Router]
    Gin --> Auth[JWT Middleware]
    Auth --> Handler[User Handler]
    Handler --> Service[User Service]
    Service --> Repo[PostgreSQL Repo]
    Repo --> DB[(PostgreSQL)]
```

## Historias de usuario

- Registro con email/password
- Login con JWT (access + refresh)
- CRUD perfil de usuario
- Paginación en listado (admin)

## Stack

- Gin, pgx/sqlx, golang-jwt, validator/v10
- PostgreSQL 15, migraciones con golang-migrate
- Docker Compose para dev

## Roadmap

1. HTTP básico + health check
2. CRUD usuarios + PostgreSQL
3. JWT auth + middleware
4. Validación + error handling
5. Docker + README + Postman collection

**Siguiente:** [P3 CRUD Órdenes](./proyecto-03-crud/)
