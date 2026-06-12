# Día 70 — Lab containerización

**Módulo:** 06 Cloud Native | **Semana:** 14 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Containerizar servicio Go completo con compose stack
- Integrar healthchecks, multi-stage build y migraciones
- Documentar runbook dev y CI build imagen
- Entregar imagen optimizada <25MB runtime

---

## Teoría

Lab semana 14: toma API REST o gRPC de semanas anteriores y entrégala **production-shaped** en Docker: multi-stage, nonroot, health probes, compose con Postgres, CI build push.

Entregables: Dockerfile, docker-compose.yml, .dockerignore, .env.example, GitHub Actions job `docker build` (preview W15). Imagen runtime distroless verificada con `docker images`.

Runbook: `docker compose up -d`, `curl /readyz`, `docker compose logs api`, troubleshooting DB connection.

Valida: container reinicia si liveness falla; readiness quita tráfico si DB pausada (simulación).

Comparación NestJS: mismo checklist Terminus + compose — Go ventaja en tamaño imagen.

Seguridad: trivy scan en CI; no root; read-only root filesystem si posible (`readOnlyRootFilesystem: true` en K8s preview).

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS production container checklist ≈ este lab. node:alpine vs distroless Go — documenta diff tamaño y attack surface.

---

## Ejemplos

### Ejemplo 1: CI build

```go
jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t app:${{ github.sha }} .
      - run: docker run --rm app:${{ github.sha }} -version
```

### Ejemplo 2: readOnlyRootFS

```go
securityContext:
  readOnlyRootFilesystem: true
  runAsNonRoot: true
volumeMounts:
  - name: tmp
    mountPath: /tmp
```

### Ejemplo 3: compose prod-like

```go
services:
  api:
    build: { context: ., target: runtime }
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/healthz"]
```


---

## Buenas prácticas

1. Imagen <25MB runtime
2. Compose dev completo
3. Healthchecks activos
4. trivy sin CRITICAL
5. README runbook

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Latest tag único | Rollback imposible | Tag git sha |
| Secrets en compose | Leak | env_file gitignore |
| Sin healthcheck | Orchestrator ciego | HEALTHCHECK+readyz |
| Root en container | CIS fail | nonroot user |

---

## Ejercicio guiado

1. Dockeriza API elegida.
2. Compose full stack.
3. Documenta runbook.
4. trivy + size check.

---

## Laboratorio

### Lab containerización

**Contexto:** Tu API Go debe desplegarse en contenedor con stack local reproducible. Containeriza con buenas prácticas production-ready.

**Requisitos:**
- Dockerfile multi-stage: build + test + runtime distroless nonroot
- Imagen runtime <25MB (documentar `docker images`)
- docker-compose: api + postgres + servicio dependencia (nats o redis)
- Healthchecks liveness/readiness en app y depends_on healthy
- Migraciones automáticas al levantar stack
- .env.example y .dockerignore correctos
- README runbook: up, logs, migrate, troubleshoot
- trivy scan documentado sin vulnerabilidades CRITICAL

**Criterios de aceptación:**
- [ ]  `docker compose up` levanta stack sin pasos manuales
- [ ]  `curl /readyz` retorna 200 con DB up, 503 con DB down
- [ ]  Imagen corre como usuario non-root (`docker inspect` User)
- [ ]  README incluye tamaño imagen y tiempo build
- [ ]  Test stage en Dockerfile pasa en CI local


---

## Reto adicional

Push imagen a GHCR con tag sha en workflow GitHub Actions.

---

## Recursos

- https://docs.docker.com/compose/
- https://github.com/aquasecurity/trivy
- https://docs.docker.com/build/building/multi-stage/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab container completo
- [ ] Imagen optimizada

**Siguiente:** [Día 71 — K8s Deployments](../../semana-15/dia-01/dia-01.md)
