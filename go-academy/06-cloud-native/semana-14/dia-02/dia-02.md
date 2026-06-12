# Día 67 — Multi-stage

**Módulo:** 06 Cloud Native | **Semana:** 14 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Separar stages build, test y runtime en Dockerfile
- Inyectar artefactos entre stages con COPY --from
- Ejecutar tests en stage CI opcional
- Comparar con pipelines NestJS build→prod image

---

## Teoría

**Multi-stage builds** permiten N stages: `AS builder`, `AS tester`, `AS runtime` — solo el último stage va a la imagen publicada. `COPY --from=builder /out/app /app` trae binarios sin compiler toolchain.

Stage test: `RUN go test ./...` en builder — falla build si tests rojos (CI gate). Alternativa: stage dedicado `FROM builder AS test` que CI targetea sin publicar.

Optimización: cache mount `RUN --mount=type=cache,target=/go/pkg/mod go mod download` en BuildKit acelera CI. `--mount=type=secret` para creds privados mod sin env en layer.

NestJS: stage npm ci + build + prune devDependencies; Go: un binario — menos stages necesarios pero test stage sigue valioso.

Distroless debug variant incluye shell para troubleshooting prod — solo emergencias. Default nonroot sin shell reduce superficie.

Documenta targets: `docker build --target runtime` vs `--target test` en Makefile.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS multi-stage: builder node → production node slim. Go: builder golang → distroless static. Azure DevOps/GitHub Actions build stage ≈ docker stage test.

---

## Ejemplos

### Ejemplo 1: Three stages

```go
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go mod download && CGO_ENABLED=0 go build -o /out/api ./cmd/api

FROM builder AS tester
RUN go test ./...

FROM gcr.io/distroless/static-debian12:nonroot AS runtime
COPY --from=builder /out/api /api
ENTRYPOINT ["/api"]
```

### Ejemplo 2: Cache mount

```go
RUN --mount=type=cache,target=/go/pkg/mod     go mod download
```

### Ejemplo 3: Makefile

```go
docker-build:
	docker build --target runtime -t myapi:$(VERSION) .
docker-test:
	docker build --target tester .
```


---

## Buenas prácticas

1. Stage runtime mínimo
2. Tests en stage CI
3. BuildKit cache mounts
4. target explícito en CI
5. No herramientas build en prod

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Single stage prod | Imagen enorme | Multi-stage |
| Skip tests docker | Regresiones prod | Stage tester |
| Copy whole builder | Leak src | Solo binario |
| Latest tag solo | No reproducible | Tag version/sha |

---

## Ejercicio guiado

1. Añade stage tester que corre -race en paquetes clave.
2. CI falla si test stage falla.
3. Runtime <20MB.
4. Documenta --target.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

BuildKit secret mount para GOPRIVATE modules en build.

---

## Recursos

- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/build/cache/
- https://github.com/moby/buildkit

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] 3 stages definidos
- [ ] Test stage en CI

**Siguiente:** [Día 68 — Healthchecks](../dia-03/dia-03.md)
