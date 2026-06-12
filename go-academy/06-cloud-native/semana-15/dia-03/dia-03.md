# Día 73 — ConfigMaps/Secrets

**Módulo:** 06 Cloud Native | **Semana:** 15 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Externalizar configuración con ConfigMaps
- Gestionar Secrets sin commitear valores
- Montar env vars y volumes en pods
- Comparar con NestJS ConfigModule y K8s secrets

---

## Teoría

**ConfigMaps** almacenan config no sensible: `config.yaml`, feature flags, `LOG_LEVEL`. **Secrets** base64 (no encriptado por defecto en etcd) — usa Sealed Secrets, External Secrets Operator o cloud KMS para prod.

Inyección: `envFrom configMapRef`, `env` individual, o `volumeMount` archivo — app lee `/config/app.yaml`. Go: `viper` o env override. NestJS ConfigModule lee env — mismo patrón 12-factor.

Nunca imagen Docker con `.env` baked. Rota secrets sin rebuild — actualiza Secret + rolling restart pods. `DATABASE_URL` siempre Secret.

RBAC: ServiceAccount por deployment con mínimo privilegio. IRSA en EKS vincula SA a IAM role — acceso S3/SSM sin keys.

Preview: Helm values separan config por entorno `values-staging.yaml`.

Validación config al boot: falla rápido si falta env requerida — semana 2 patterns.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS ConfigModule.forRoot envFilePath ≈ envFrom K8s. @nestjs/config Joi validation ≈ validate env en Go boot. Kubernetes Secret ≈ AWS SSM Parameter Store via External Secrets.

---

## Ejemplos

### Ejemplo 1: configmap

```go
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: info
  APP_CONFIG: |
    server:
      port: 8080
```

### Ejemplo 2: secret env

```go
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: api-secrets
        key: database-url
```

### Ejemplo 3: volume mount

```go
volumeMounts:
  - name: config
    mountPath: /etc/app
    readOnly: true
volumes:
  - name: config
    configMap:
      name: api-config
```


---

## Buenas prácticas

1. Secrets fuera de git
2. Config validada al boot
3. DATABASE_URL en Secret
4. IRSA/External Secrets prod
5. Rolling restart tras secret rotate

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Secret en repo base64 | Leak git | Sealed/External Secrets |
| ConfigMap passwords | Mal clasificado | Usa Secret |
| Sin validate boot | Runtime crash | Fail fast main |
| 644 en Secret mount | World readable | defaultMode 0400 |

---

## Ejercicio guiado

1. ConfigMap LOG_LEVEL + Secret DATABASE_URL fake.
2. Pod lee ambos.
3. Cambia ConfigMap → restart → nuevo valor.
4. Documenta External Secrets preview.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

External Secrets Operator pull desde AWS SSM en EKS.

---

## Recursos

- https://kubernetes.io/docs/concepts/configuration/configmap/
- https://kubernetes.io/docs/concepts/configuration/secret/
- https://external-secrets.io/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] ConfigMap montado
- [ ] Secret como env

**Siguiente:** [Día 74 — AWS ECS/EKS](../dia-04/dia-04.md)
