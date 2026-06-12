# Día 66 — Dockerfile

**Módulo:** 06 Cloud Native | **Semana:** 14 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Escribir Dockerfile idiomático para servicios Go
- Optimizar layers, .dockerignore y usuario no-root
- Compilar binario estático o con CGO según necesidad
- Comparar con Dockerfile NestJS multi-stage Node

---

## Teoría

Un **Dockerfile** para Go típico: stage build con `golang:1.22-alpine`, `COPY go.mod go.sum`, `go mod download`, `COPY .`, `CGO_ENABLED=0 go build -o /app/server ./cmd/api`. Stage runtime: `distroless` o `alpine` + binario — imagen final <20MB vs cientos en Node.

**Layers cache**: separa dependencias (`go mod download`) del código fuente — rebuild rápido en CI. `.dockerignore` excluye `.git`, `tmp`, `*_test.go` coverage, `.env` — nunca copies secretos al context.

Usuario no-root: `USER 65532:65532` en distroless nonroot. Permisos: no escribir en filesystem excepto `/tmp` si necesario. NestJS Dockerfile suele necesitar más paquetes OS — Go static binary simplifica.

Variables build: `ARG VERSION` + `-ldflags "-X main.version=$VERSION"` para inyectar versión. Multi-arch: `docker buildx` para arm64 en Mac M + amd64 en cloud.

Health: no CMD curl en alpine mínima — usa binary con `/healthz` HTTP o `HEALTHCHECK` con wget si alpine.

Seguridad: escanea con `trivy image`; pin base image digests en prod (`golang@sha256:...`).

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

---

## Comparación con TypeScript

NestJS Dockerfile: node:20-alpine npm ci + npm run build + node dist/main. Go: compile once, run binary — sin node_modules en prod. PM2 cluster ↔ réplicas K8s, no proceso manager en container.

---

## Ejemplos

### Ejemplo 1: Dockerfile simple

```go
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /server ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

### Ejemplo 2: dockerignore

```go
.git
.env
*.md
coverage.out
tmp/
Dockerfile*
```

### Ejemplo 3: ldflags version

```go
RUN go build -ldflags="-X main.version=${VERSION}" -o /server ./cmd/api
```


---

## Buenas prácticas

1. Multi-stage siempre
2. .dockerignore sin secretos
3. CGO_ENABLED=0 por defecto
4. Usuario nonroot
5. Pin base images

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| COPY . antes mod download | Cache invalidada | Mod download primero |
| Root user | Riesgo seguridad | USER nonroot |
| Secrets en ARG | Leak en layers | Runtime env/SSM |
| Imagen golang en prod | 500MB+ | Solo binario distroless |

---

## Ejercicio guiado

1. Dockerfile para API semana 7.
2. Build local imagen <25MB.
3. Run con -p 8080:8080.
4. trivy scan sin CRITICAL.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Buildx multi-platform amd64+arm64 push a registry.

---

## Recursos

- https://docs.docker.com/build/building/best-practices/
- https://github.com/GoogleContainerTools/distroless
- https://go.dev/doc/install

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Imagen multi-stage
- [ ] Corre como nonroot

**Siguiente:** [Día 67 — Multi-stage](../dia-02/dia-02.md)
