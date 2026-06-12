# Día 31 — PostgreSQL

**Módulo:** 02 Backend | **Semana:** 7 | **Día:** 1

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Conectar servicios Go a PostgreSQL con pool de conexiones
- Comprender tipos SQL, NULL, transacciones ACID y isolation
- Diseñar schemas alineados a agregados de dominio
- Comparar acceso raw SQL con Prisma/TypeORM en NestJS

---

## Teoría

**PostgreSQL** es el RDBMS default en backends Go cloud-native: JSONB, arrays, full-text, extensiones, ACID robusto. Driver puro `database/sql` + `pgx` o `jackc/pgx/v5/stdlib` — NestJS usa Prisma/TypeORM como ORM; Go frecuentemente prefiere SQL explícito + sqlx para productividad sin ORM pesado.

**database/sql** abstrae pool: `sql.Open("pgx", dsn)` no conecta hasta Ping. Configura `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime` — evita agotar conexiones DB y stale connections tras failover. DSN via env `DATABASE_URL` — nunca hardcode credentials.

Tipos Go ↔ Postgres: `TEXT`, `TIMESTAMPTZ` → `time.Time`; nullable → `sql.NullString` o punteros `*string`. JSONB → `json.RawMessage` o structs custom Scan/Value. UUID con `github.com/google/uuid`. Arrays pgx nativo — sqlx limitado.

**Transacciones**: `tx, _ := db.BeginTx(ctx, nil)` — `Commit`/`Rollback` con defer pattern. Use cases que mutan múltiples tablas en una unidad. Isolation: default READ COMMITTED — entiende phantom reads en reporting. Context cancel propaga a queries.

Schema design: tablas por agregado, FK con índices, soft delete `deleted_at` opcional, `created_at/updated_at` timestamps. Migraciones versionadas (día 7.3) — no `AutoMigrate` silencioso en prod como TypeORM a veces.

Observabilidad DB: log slow queries, pg_stat_statements, trace OpenTelemetry en pgx. Health readiness Ping. Connection errors wrapped — no expongas DSN en logs.

Connection string desde env; pool sizing: `MaxOpenConns` ≈ (cores * 2) + spindle effective, ajusta con métricas. `MaxIdleConns` y `ConnMaxLifetime` evitan conexiones stale detrás de LB.

Usa context en queries para cancelar si cliente aborta. NestJS TypeORM pool ↔ `sql.DB` pool configurado en pgx/sqlx.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Prisma schema ≈ SQL migrations + structs Go manual. TypeORM Entity ≈ struct + sql tags. `@Transaction()` decorator ≈ BeginTx/Commit manual. Prisma Client findMany ≈ QueryContext + Scan loop. Nest Config DATABASE_URL igual en Go.

---

## Ejemplos

### Ejemplo 1: Pool conexión

```go
func NewDB(dsn string) (*sql.DB, error) {
    db, err := sql.Open("pgx", dsn)
    if err != nil {
        return nil, err
    }
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(5)
    db.SetConnMaxLifetime(30 * time.Minute)
    if err := db.PingContext(context.Background()); err != nil {
        return nil, err
    }
    return db, nil
}
```

### Ejemplo 2: Transacción

```go
func Transfer(ctx context.Context, db *sql.DB, from, to int64, amount decimal.Decimal) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()
    // debit + credit queries...
    return tx.Commit()
}
```

### Ejemplo 3: Nullable scan

```go
type Profile struct {
    Bio *string
}

func scanProfile(row *sql.Row) (Profile, error) {
    var p Profile
    err := row.Scan(&p.Bio) // NULL → nil pointer
    return p, err
}
```


---

## Buenas prácticas

1. Pool limits configurados
2. DSN desde env/secrets manager
3. Transacciones en use cases multi-tabla
4. Punteros o sql.Null* para nullable
5. Ping en readiness probe

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| sql.Open sin Ping | Fallo tardío | PingContext al bootstrap |
| Conn pool ilimitado | Agota Postgres | SetMaxOpenConns |
| String para timestamps | Timezone bugs | TIMESTAMPTZ + time.Time |
| Defer sin Rollback en error | Tx leak | defer tx.Rollback() |

---

## Ejercicio guiado

1. Docker Postgres local + NewDB con env DSN.
2. Tabla users manual CREATE (temp, migraciones día 3).
3. Insert + SelectOne con database/sql puro.
4. Test integración con testcontainers o Docker.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Wrapper DB que loguea queries >100ms con slog.

---

## Recursos

- https://pkg.go.dev/database/sql
- https://github.com/jackc/pgx
- https://www.postgresql.org/docs/current/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Pool configurado
- [ ] Transacciones comprendidas

**Siguiente:** [Día 32 — sqlx y pgx CRUD](../dia-02/dia-02.md)
