# Día 33 — Migraciones

**Módulo:** 02 Backend | **Semana:** 7 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Gestionar schema evolution con golang-migrate o goose
- Escribir migraciones up/down reversibles
- Integrar migraciones en CI/CD y startup controlado
- Comparar con Prisma migrate y TypeORM migrations

---

## Teoría

**Migraciones** versionan cambios DDL/DML en archivos numerados: `000001_create_users.up.sql` + `.down.sql`. Herramientas: **golang-migrate/migrate**, **pressly/goose**, **rubenv/sql-migrate**. Ejecuta up en deploy; down para rollback planificado — no auto-down en prod sin runbook.

**golang-migrate**: CLI `migrate -path ./migrations -database $DATABASE_URL up`. En Go embebido: `migrate.New` + `m.Up()`. Lock advisory en Postgres evita concurrent migrate en multi-instance — solo un pod migra, resto espera o skip.

Buenas migraciones: una preocupación por file (create table OR add column, no ambos masivos). Índices CONCURRENTLY en Postgres para no lock table prod. Backfill data en batches — no UPDATE masivo blocking. Down debe revertir up exactamente en dev.

NestJS Prisma `migrate dev` genera SQL; TypeORM `migration:run` similar. Go no tiene schema-from-code default — SQL es source of truth explícito. **sqlc** consume mismo schema — alinea migraciones + queries generadas.

CI: job migrate up en staging antes de deploy app; test que migraciones aplican en DB limpia. Seed data en scripts separados `seeds/` no mezclados con DDL. Nunca editar migración ya aplicada en prod — nueva migración corrective.

Embed migrations en binary con `//go:embed migrations/*` — útil air-gapped deploys. Documenta versión schema en tabla `schema_migrations` automática por tool.

Migraciones con golang-migrate o goose; una migración por cambio lógico, reversibles cuando posible. CI aplica migrate up en integration tests. NestJS migrations ↔ mismos archivos SQL versionados.

Nunca edites migración ya aplicada en prod — crea nueva. Seed data solo en dev/staging, nunca automático en prod.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Prisma migrate SQL files ≈ goose up/down. prisma db push (dev only) ≈ NO equivalente prod — siempre migraciones. TypeORM MigrationInterface ≈ SQL files. Nest no migra auto al boot — Go tampoco salvo init container K8s pattern.

---

## Ejemplos

### Ejemplo 1: Migration SQL up

```go
-- 000001_create_users.up.sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);
CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;
```

### Ejemplo 2: Migration down

```go
-- 000001_create_users.down.sql
DROP TABLE IF EXISTS users;
```

### Ejemplo 3: Migrate en Go

```go
func RunMigrations(dsn string) error {
    m, err := migrate.New("file://migrations", dsn)
    if err != nil {
        return err
    }
    if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
        return err
    }
    return nil
}
```


---

## Buenas prácticas

1. Up/down pairs siempre en dev
2. Una preocupación por migración
3. Migrate job separado o init container
4. No editar migraciones aplicadas
5. Índices pesados CONCURRENTLY en prod

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Solo up sin down | Rollback imposible | Escribe down |
| Migrate en cada pod | Race | Advisory lock o job único |
| DDL + backfill masivo junto | Downtime | Split migraciones |
| Editar 000003 ya en prod | Drift | Nueva 000004 fix |

---

## Ejercicio guiado

1. goose init migrations/.
2. create_users up/down.
3. add_role_column segunda migración.
4. Test TestMain migrate up + repo CRUD.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Script CI que aplica migraciones en testcontainers y corre tests integración.

---

## Recursos

- https://github.com/golang-migrate/migrate
- https://github.com/pressly/goose
- https://github.com/sqlc-dev/sqlc

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Up/down escritos
- [ ] Migrate en CI

**Siguiente:** [Día 34 — JWT](../dia-04/dia-04.md)
