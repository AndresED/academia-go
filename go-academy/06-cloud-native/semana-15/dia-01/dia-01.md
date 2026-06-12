# Día 71 — K8s Deployments

**Módulo:** 06 Cloud Native | **Semana:** 15 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir Deployments, ReplicaSets y rolling updates
- Configurar resources requests/limits y probes
- Gestionar rollbacks y revision history
- Comparar con despliegue NestJS en K8s

---

## Teoría

Un **Deployment** K8s declara estado deseado: imagen, réplicas, estrategia rolling update. `kubectl apply -f deployment.yaml` — controlador ReplicaSet mantiene pods. RollingUpdate: `maxSurge`, `maxUnavailable` controlan velocidad deploy sin downtime.

Pod spec: container image con tag inmutable (git sha), `resources.requests/limits` CPU/mem — sin limits, noisy neighbor; sin requests, scheduling impredecible. Go binarios compactos permiten limits modestos (128Mi-256Mi típico API).

Probes del día 14 integradas en pod spec. `revisionHistoryLimit` conserva rollbacks. `kubectl rollout undo deployment/api` revierte.

NestJS en K8s: mismo Deployment YAML — diferencia en recursos (Node más RAM). Sidecar logging/mesh opcional.

Labels/selectors: `app: api`, `version: v1` — Service selector enruta tráfico. Annotations para prometheus scrape.

GitOps: ArgoCD/Flux aplican manifests desde repo — manual kubectl solo dev.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS Helm chart ≈ Deployment+Service+Ingress templates. PM2 cluster no aplica en K8s — réplicas Deployment. HPA (día siguiente mental) escala pods.

---

## Ejemplos

### Ejemplo 1: deployment.yaml

```go
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: ghcr.io/org/api:abc123
          resources:
            requests: { memory: "128Mi", cpu: "100m" }
            limits: { memory: "256Mi", cpu: "500m" }
          ports: [{ containerPort: 8080 }]
```

### Ejemplo 2: rollout

```go
kubectl rollout status deployment/api
kubectl rollout history deployment/api
kubectl rollout undo deployment/api --to-revision=2
```

### Ejemplo 3: strategy

```go
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```


---

## Buenas prácticas

1. Image tag inmutable sha
2. requests y limits definidos
3. maxUnavailable 0 en prod
4. Probes en pod spec
5. Labels consistentes

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| latest tag | Rollback ambiguo | Tag git sha |
| Sin resources | OOMKill aleatorio | Define limits |
| maxUnavailable 100% | Downtime | 0 o 1 surge |
| Single replica prod | No HA | ≥2 réplicas |

---

## Ejercicio guiado

1. Deployment 3 réplicas API containerizada.
2. Rolling update imagen nueva.
3. Rollback a revisión anterior.
4. Verifica pods Running.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

HPA basado en CPU para Deployment api min 2 max 10.

---

## Recursos

- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
- https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Deployment aplicado
- [ ] Rolling update probado

**Siguiente:** [Día 72 — Services/Ingress](../dia-02/dia-02.md)
