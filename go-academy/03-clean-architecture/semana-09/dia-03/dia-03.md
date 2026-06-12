# Día 43 — Integration tests

**Módulo:** 03 Clean Architecture | **Semana:** 9 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diseñar tests de integración con testcontainers y httptest
- Aplicar TestMain para setup/teardown global de DB
- Testear flujos HTTP end-to-end contra dependencias reales
- Comparar con e2e NestJS Supertest y test containers

---

## Teoría

**Integration tests** verifican adapters con dependencias reales: Postgres testcontainers, HTTP server real httptest.NewServer o Gin `ServeHTTP`. Más lentos que unit — ejecuta subset CI o tag `integration`. Nest `@nestjs/testing` e2e module + Supertest equivalente.

**testcontainers-go**: levanta Docker Postgres/Redis en test — `postgres.RunContainer` expone connection string. Requiere Docker en CI (GitHub Actions service container alternativa). Cleanup terminate container defer.

**TestMain**: `func TestMain(m *testing.M) { setup(); code := m.Run(); teardown(); os.Exit(code) }` — migrate schema once, shared pool read-only tests o tx rollback per test pattern.

HTTP e2e: `ts := httptest.NewServer(router)` client calls real URLs. Assert status, JSON body, headers. Auth flow: register, login, use token — full L03 regression suite.

Isolation: transacción rollback per test (`BEGIN; defer ROLLBACK`) evita pollution — pgx supports. Parallel integration tests cautela shared DB — `-parallel` limit or separate schemas.

Fixtures: SQL seed en testdata/ applied post migrate. Factory functions `NewTestUser(t)` crea data via API o repo. No dependas orden ejecución tests.

Integration tests con build tag `//go:build integration` para separar de unit rápidos. testcontainers-go levanta Postgres real; aplica migraciones antes del suite.

Paraleliza tests integration con cuidado — aislamiento por schema o DB dedicada.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest e2e app.init + request(app.getHttpServer()) ≈ httptest.NewServer + http.Client. Testcontainers ≈ @testcontainers/postgresql Jest. beforeAll migrate ≈ TestMain. Prisma test env DB — mismo pattern DSN test.

---

## Ejemplos

### Ejemplo 1: TestMain migrate

```go
func TestMain(m *testing.M) {
    ctx := context.Background()
    container, dsn := startPostgres(ctx)
    defer container.Terminate(ctx)
    db = mustMigrate(dsn)
    os.Exit(m.Run())
}
```

### Ejemplo 2: HTTP e2e

```go
func TestCreateOrderE2E(t *testing.T) {
    srv := httptest.NewServer(app.Router())
    defer srv.Close()

    body := `{"customer_id":"c1","items":[{"sku":"A","qty":2}]}`
    resp, err := http.Post(srv.URL+"/api/v1/orders", "application/json", strings.NewReader(body))
    require.NoError(t, err)
    require.Equal(t, http.StatusCreated, resp.StatusCode)
}
```

### Ejemplo 3: testcontainers

```go
func startPostgres(ctx context.Context) (testcontainers.Container, string) {
    req := testcontainers.ContainerRequest{
        Image:        "postgres:16-alpine",
        ExposedPorts: []string{"5432/tcp"},
        Env: map[string]string{"POSTGRES_PASSWORD": "test"},
    }
    c, _ := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: req,
        Started:          true,
    })
    // resolve DSN from mapped port...
    return c, dsn
}
```


---

## Buenas prácticas

1. Tag integration build tag o naming
2. TestMain migrate once
3. Tx rollback o truncate between tests
4. httptest e2e critical flows
5. Docker testcontainers en CI documentado

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Tests order dependent | Flaky | Isolated data per test |
| Shared prod DSN | Disaster | Dedicated test DB |
| No cleanup containers | CI disk full | defer Terminate |
| Sleep wait DB ready | Flaky | Wait strategy testcontainers |

---

## Ejercicio guiado

1. TestMain + testcontainers Postgres.
2. Integration test UserRepo Create+Find.
3. HTTP e2e register/login/me flow.
4. Makefile target test-integration.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Parallel-safe tests con schema UUID por test run.

---

## Recursos

- https://golang.testcontainers.org/
- https://pkg.go.dev/net/http/httptest
- https://go.dev/doc/tutorial/add-a-test

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] TestMain setup DB
- [ ] E2E httptest flow

**Siguiente:** [Día 44 — Observabilidad con slog](../dia-04/dia-04.md)
