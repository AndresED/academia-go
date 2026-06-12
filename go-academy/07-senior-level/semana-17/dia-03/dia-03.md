# Día 83 — Multi-tenant

**Módulo:** 07 Senior Level | **Semana:** 17 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Implementar aislamiento por tenant_id en datos y requests
- Estrategias: shared DB row-level, schema-per-tenant, DB-per-tenant
- Propagar tenant en context, JWT y queries
- Comparar con multi-tenant NestJS y Prisma middleware

---

## Teoría

**Multi-tenant** SaaS: cada cliente (tenant) aislado lógicamente. Estrategias: **shared DB** con `tenant_id` columna (más común), **schema per tenant** (Postgres schemas), **DB per tenant** (enterprise aislamiento máximo).

Propagación: JWT claim `tenant_id` → middleware → `context.WithValue` → repos añaden `WHERE tenant_id = $1` siempre — **nunca** confiar en query param sin validar membership.

Row-level security PostgreSQL opcional segunda línea defensa. Tests: usuario tenant A no lee datos tenant B — obligatorio.

NestJS: middleware extrae tenant, TypeORM filter global, Prisma `$use` middleware ≈ mismo patrón Go.

Recursos compartidos: rate limits por tenant, quotas, métricas labels `tenant_id` cardinality caution — agregar alto cardinalidad en prometheus cuidado.

Onboarding tenant: provisioning schema/rows, subdomain `acme.app.com` routing ingress.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

NestJS CLS tenant middleware ≈ context.WithValue tenant. Prisma multi-tenant patterns doc ≈ WHERE tenant_id. Cognito custom tenant claim ↔ JWT.

---

## Ejemplos

### Ejemplo 1: Middleware tenant

```go
func TenantMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        tid, err := tenantFromJWT(r)
        if err != nil {
            http.Error(w, "unauthorized", 401)
            return
        }
        ctx := context.WithValue(r.Context(), tenantKey, tid)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

### Ejemplo 2: Repo scoped

```go
func (r *OrderRepo) List(ctx context.Context) ([]Order, error) {
    tid := TenantFrom(ctx)
    return r.q(ctx, `SELECT * FROM orders WHERE tenant_id = $1`, tid)
}
```

### Ejemplo 3: RLS postgres

```go
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```


---

## Buenas prácticas

1. tenant_id en toda query
2. JWT claim validado
3. Tests cross-tenant deny
4. RLS opcional defense depth
5. Rate limit por tenant

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| tenant_id query param | Spoofing | Solo JWT trusted |
| Olvidar WHERE tenant | Data leak | Lint repos |
| tenant en logs PII | Compliance | Hash o omit |
| DB per tenant sin automatizar | Ops hell | Provisioning script |

---

## Ejercicio guiado

1. Middleware tenant JWT.
2. Repos scoped.
3. Test A no ve B.
4. Documenta estrategia elegida.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Schema-per-tenant provisioning job para enterprise tier.

---

## Recursos

- https://docs.microsoft.com/en-us/azure/architecture/guide/multitenant/overview
- https://www.prisma.io/docs/guides/multitenancy
- https://www.citusdata.com/blog/2016/03/30/five-ways-to-scale-postgres-for-multi-tenant-apps/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Tenant en context
- [ ] Cross-tenant test deny

**Siguiente:** [Día 84 — Capstone planning](../dia-04/dia-04.md)
