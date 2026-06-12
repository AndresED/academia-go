# Día 32 — sqlx y pgx CRUD

**Módulo:** 02 Backend | **Semana:** 7 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Ejecutar CRUD con jmoiron/sqlx y tags db struct
- Usar pgx pool nativo para performance y COPY
- Implementar repositorios con queries parametrizadas
- Evitar SQL injection y N+1 queries

---

## Teoría

**sqlx** extiende database/sql: `GetContext`, `SelectContext`, struct scan via `` `db:"email"` `` tags, `NamedExec` para inserts legibles. Ideal equipos que vienen de ORM y quieren SQL visible. `sqlx.In` expande slices en IN clauses — cuidado con límites de params.

**pgx/v5** pool nativo: mejor performance, batch, COPY, LISTEN/NOTIFY. `pgxpool.Pool` para apps high-throughput. Puedes usar pgx como driver stdlib o API nativa — elige uno por repo para consistencia. sqlc genera Go type-safe desde SQL — alternativa moderna a escribir boilerplate.

**CRUD patterns**: Create `INSERT RETURNING id`; Read `SELECT ... WHERE id=$1`; Update `UPDATE ... WHERE id=$1` check RowsAffected; Delete hard o soft `UPDATE deleted_at`. Siempre placeholders `$1,$2` — nunca concat user input. Repository interface en domain, impl postgres en infra.

**N+1**: carga lista users luego query orders por user — usa JOIN o batch query `WHERE user_id = ANY($1)`. Prisma include ≈ JOIN explícito. Paginación: `LIMIT/OFFSET` simple o keyset `WHERE id > $cursor LIMIT n` para scale.

Context en cada query: `db.GetContext(ctx, &u, query, id)` — cancelación si client abort. Timeout per query via context.WithTimeout. Rows.Err() después iteración — no olvides check.

Testing repo: testcontainers-go levanta Postgres real; o sqlite no aplica features PG — prefer PG container. Fixtures SQL en testdata/. Migrate schema en TestMain.

sqlx simplifica scan a struct; pgx ofrece mejor performance y tipos PostgreSQL nativos. Elige pgx/v5 para servicios nuevos; sqlx si el equipo viene de database/sql clásico.

Named queries y `sqlx.In` para IN clauses dinámicos — evita concatenar SQL. Siempre placeholders `$1` en pgx, nunca interpolación de strings.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

Prisma user.create ≈ NamedExec INSERT RETURNING. findUnique ≈ GetContext. TypeORM Repository ≈ struct postgresUserRepo. @Column() ≈ db struct tag. Prisma $queryRaw ≈ QueryContext raw — mismo SQL explícito en Go.

---

## Ejemplos

### Ejemplo 1: sqlx Get Select

```go
type User struct {
    ID    uuid.UUID `db:"id"`
    Email string    `db:"email"`
}

func (r *UserRepo) FindByID(ctx context.Context, id uuid.UUID) (User, error) {
    var u User
    err := r.db.GetContext(ctx, &u,
        `SELECT id, email FROM users WHERE id = $1 AND deleted_at IS NULL`, id)
    return u, err
}
```

### Ejemplo 2: NamedExec insert

```go
func (r *UserRepo) Create(ctx context.Context, u *User) error {
    query := `INSERT INTO users (id, email, password_hash)
              VALUES (:id, :email, :password_hash) RETURNING created_at`
    rows, err := r.db.NamedQueryContext(ctx, query, u)
    if err != nil {
        return err
    }
    defer rows.Close()
    if rows.Next() {
        return rows.Scan(&u.CreatedAt)
    }
    return errors.New("no returning row")
}
```

### Ejemplo 3: pgx pool

```go
pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
if err != nil {
    return err
}
defer pool.Close()
var email string
err = pool.QueryRow(ctx, "SELECT email FROM users WHERE id=$1", id).Scan(&email)
```


---

## Buenas prácticas

1. Queries parametrizadas siempre
2. Repository interface en domain
3. Context en cada query
4. Check RowsAffected en updates/deletes
5. Keyset pagination en listados grandes

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| fmt.Sprintf SQL | Injection | Placeholders $1 |
| Select sin LIMIT | OOM en prod | Paginación obligatoria |
| Olvidar rows.Close | Leak conexiones | defer rows.Close() |
| sqlx + pgx mezclados | Confusión | Un driver por repo |

---

## Ejercicio guiado

1. UserRepo sqlx CRUD completo.
2. List con paginación limit/offset.
3. Soft delete Update deleted_at.
4. Test integración testcontainers.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa ListUsers con keyset pagination por UUID v7.

---

## Recursos

- https://jmoiron.github.io/sqlx/
- https://github.com/jackc/pgx
- https://github.com/sqlc-dev/sqlc

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] CRUD parametrizado
- [ ] Repository pattern

**Siguiente:** [Día 33 — Migraciones](../dia-03/dia-03.md)
