# Día 75 — CI/CD GitHub Actions

**Módulo:** 06 Cloud Native | **Semana:** 15 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Pipeline CI: lint, test, race, build imagen
- CD: push ECR y deploy K8s/ECS en merge main
- Gestionar secrets GitHub y environments
- Comparar con Azure DevOps / GitLab CI NestJS

---

## Teoría

**GitHub Actions** workflow `.github/workflows/ci.yml`: triggers `pull_request` y `push main`. Jobs: `lint` (golangci-lint), `test` (`go test -race ./...`), `build` (docker buildx), `deploy` (solo main con environment approval).

Secrets: `AWS_ROLE_ARN` OIDC federation — sin AWS keys long-lived en GitHub. `kubectl` con kubeconfig secret o GitOps ArgoCD sync.

Cache: `actions/cache` go mod; buildkit cache para Docker layers. Matrix: go 1.22 en ubuntu-latest.

NestJS CI: `npm ci`, `npm test`, `docker build` — misma estructura. Semantic release opcional.

Quality gates: branch protection requires CI green; deploy manual approval production environment.

Artifacts: subir coverage, trivy SARIF a Security tab.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS GitHub Actions template ≈ este pipeline. Azure Pipelines service connections ↔ OIDC AWS. Dependabot para go.mod modules.

---

## Ejemplos

### Ejemplo 1: ci.yml

```go
name: CI
on: [pull_request, push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "1.22" }
      - run: go test -race ./...
      - run: golangci-lint run
  docker:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: docker/build-push-action@v5
        with:
          push: ${{ github.ref == "refs/heads/main" }}
          tags: ghcr.io/org/api:${{ github.sha }}
```

### Ejemplo 2: OIDC AWS

```go
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
    aws-region: us-east-1
```

### Ejemplo 3: environment

```go
deploy-prod:
  environment: production
  needs: docker
  if: github.ref == "refs/heads/main"
```


---

## Buenas prácticas

1. CI en cada PR
2. OIDC sin AWS keys
3. Deploy prod con approval
4. trivy en pipeline
5. Tag imagen git sha

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| AWS keys en secrets | Rotación difícil | OIDC role |
| Skip test deploy | Regresiones | needs: test |
| Push latest solo | No rollback | sha tag |
| Sin branch protection | Merge roto | Require CI |

---

## Ejercicio guiado

1. Workflow CI completo para repo lab.
2. docker push GHCR en main.
3. Badge README status.
4. Documenta secrets necesarios.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

ArgoCD Application manifest sync automático post-push GHCR.

---

## Recursos

- https://docs.github.com/en/actions
- https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- https://github.com/golangci/golangci-lint-action

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] GitHub Actions CI verde
- [ ] Imagen publicada en main

**Siguiente:** [Día 76 — Benchmarking](../../semana-16/dia-01/dia-01.md)
