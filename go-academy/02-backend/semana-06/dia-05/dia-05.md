# Día 30 — API versionada

**Módulo:** 02 Backend | **Semana:** 6 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diseñar estrategias de versionado URL, header y content negotiation
- Montar grupos Gin v1/v2 con handlers y DTOs evolutivos
- Documentar deprecación y sunset de versiones
- Alinear con prácticas OpenAPI y NestJS versioning

---

## Teoría

**Versionado URL** `/api/v1/users` es el más común en REST público: visible en logs, proxies, client code. Gin: `v1 := r.Group("/api/v1")`, `v2 := r.Group("/api/v2")` con handlers distintos o shared service con mappers diferentes.

**Header versioning** `Accept: application/vnd.myapp.v2+json` — menos ruido en URL, más complejo en caching/docs. Nest `@Version('2')` soporta ambos. Elige una estrategia por producto — no mezcles sin documentar.

Evolución DTOs: v2 puede añadir campos, renombrar con alias JSON temporal, o breaking changes en path separado. **Deprecation headers**: `Sunset`, `Deprecation` RFC — clients migran antes de removal. Mantén v1 frozen salvo security patches.

Shared domain, distint transport: `UserService` único; `UserHandlerV1` y `UserHandlerV2` mapean a DTOs distintos. Evita duplicar lógica negocio — solo capa HTTP difiere. Feature flags para rollout gradual v2.

OpenAPI por versión: `openapi-v1.yaml`, `openapi-v2.yaml` — Swagger UI selector. Contract tests (Pact) entre versiones si mobile clients dependen.

Testing: suite separada `handler/v1`, `handler/v2` — mismos casos negocio, distintos JSON shapes expected. Integration test que ambas versiones coexisten en mismo server.

Versionado URL `/v1/` es explícito y simple; header `Accept-Version` para clientes avanzados. Deprecación: header `Sunset`, documentación OpenAPI y período de gracia.

OpenAPI con swaggo/swag o oapi-codegen mantiene contrato sincronizado. Genera clients TS desde OpenAPI para frontends — mismo flujo que NestJS Swagger.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest `@Controller({ version: '1' })` + VersioningType.URI ≈ gin Group /api/v1. VERSION_NEUTRAL ≈ unversioned health. Header versioning Nest Config ≈ middleware que lee Accept. Swagger multi-version ≈ dos spec files.

---

## Ejemplos

### Ejemplo 1: v1/v2 groups

```go
v1 := r.Group("/api/v1")
{
    h1 := handler.NewUserHandlerV1(userSvc)
    h1.Register(v1)
}
v2 := r.Group("/api/v2")
{
    h2 := handler.NewUserHandlerV2(userSvc)
    h2.Register(v2)
}
```

### Ejemplo 2: DTO v2 breaking

```go
// v1
type UserResponseV1 struct {
    ID    int    `json:"id"`
    Email string `json:"email"`
}
// v2 — UUID string ID
type UserResponseV2 struct {
    ID    string `json:"id"`
    Email string `json:"email"`
    Name  string `json:"name"`
}
```

### Ejemplo 3: Deprecation middleware

```go
func deprecation(sunset time.Time) gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("Deprecation", "true")
        c.Header("Sunset", sunset.Format(http.TimeFormat))
        c.Next()
    }
}
```


---

## Buenas prácticas

1. URL version prefix consistente
2. Domain compartido, DTOs por versión
3. Deprecation headers documentados
4. OpenAPI spec por versión
5. Tests coexistencia v1+v2

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Breaking change en v1 | Rompe clients | Solo en v2 |
| Duplicar service logic | Drift bugs | Shared service layer |
| Sin sunset date | Clients eternos v1 | Header Sunset + comms |
| Version en query string | Cache busting | Prefer path o header |

---

## Ejercicio guiado

1. User API v1 (int ID) y v2 (UUID) mismo service.
2. Deprecation middleware en v1 con Sunset header.
3. Tests JSON shape distinto por versión.
4. README política versionado.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Middleware que rechaza v1 tras fecha Sunset retornando 410 Gone.

---

## Recursos

- https://gin-gonic.com/docs/examples/group-routes/
- https://nestjs.com/docs/techniques/versioning
- https://spec.openapis.org/oas/latest.html

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Groups v1/v2
- [ ] Deprecation documentada

**Siguiente:** [Día 31 — PostgreSQL](../../semana-07/dia-01/dia-01.md)
