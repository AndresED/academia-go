# Día 69 — docker-compose

**Módulo:** 06 Cloud Native | **Semana:** 14 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Orquestar app Go, Postgres, NATS y redis con compose
- Configurar networks, volumes y depends_on healthy
- Gestionar variables entorno y secrets en desarrollo
- Comparar con docker-compose NestJS típico

---

## Teoría

**docker-compose** define multi-container dev stack en YAML: services, networks, volumes. Go API + `postgres:16` + `nats:2` + redis — un `docker compose up` levanta entorno local idéntico entre devs.

`depends_on` con `condition: service_healthy` espera postgres ready antes de migrar. Healthcheck en compose para postgres: `pg_isready`. Volumes nombrados persisten data DB entre restarts.

Env: `.env` file (gitignored) con `DATABASE_URL`; compose `env_file` o `environment`. **No commitees secrets** — `.env.example` con placeholders. NestJS compose similar con `nestjs-app` + db.

Networks: red interna `backend`; solo API expone puerto 8080 al host. Servicios internos sin publish ports — seguridad.

Profiles: `profiles: ["full"]` para opcionales (prometheus). `docker compose --profile full up`.

Integración dev workflow: `make up`, `make migrate`, `make down -v` para reset. Hot reload con air/fresh montando volume código — solo dev.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS docker-compose: api + postgres + redis + rabbitmq. Misma estructura; Go binario en container vs node dist. Prisma migrate ↔ golang-migrate container one-shot.

---

## Ejemplos

### Ejemplo 1: compose.yml

```go
services:
  api:
    build: .
    ports: ["8080:8080"]
    env_file: .env
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: dev
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    volumes: [pgdata:/var/lib/postgresql/data]
volumes:
  pgdata: {}
```

### Ejemplo 2: migrate service

```go
migrate:
    image: migrate/migrate
    volumes: ["./migrations:/migrations"]
    command: ["-path", "/migrations", "-database", "$$DATABASE_URL", "up"]
    depends_on:
      db: { condition: service_healthy }
```

### Ejemplo 3: .env.example

```go
DATABASE_URL=postgres://postgres:dev@db:5432/app?sslmode=disable
NATS_URL=nats://nats:4222
```


---

## Buenas prácticas

1. depends_on healthy
2. .env.example sin secretos reales
3. Solo API expone puertos
4. Volumes para DB
5. Makefile up/down

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| depends_on sin health | API crash loop | service_healthy |
| Password en YAML | Leak repo | env_file gitignored |
| Publish all ports | Superficie | Red interna |
| Sin volumen DB | Data loss restart | Named volume |

---

## Ejercicio guiado

1. compose con api+postgres+nats.
2. Migrate job on up.
3. API conecta via service names.
4. README quickstart.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade prometheus+grafana profile opcional para métricas dev.

---

## Recursos

- https://docs.docker.com/compose/
- https://docs.docker.com/compose/how-tos/startup-order/
- https://github.com/golang-migrate/migrate

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Compose up funcional
- [ ] Migrate automático

**Siguiente:** [Día 70 — Lab containerización](../dia-05/dia-05.md)
