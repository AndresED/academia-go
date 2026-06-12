# Día 20 — Lab CLI Tareas

**Módulo:** 01 Fundamentos | **Semana:** 4 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Construir CLI completa de gestión de tareas con Cobra
- Persistir estado en JSON con I/O robusto
- Aplicar validación, exit codes y tests
- Entregar proyecto portfolio L01 listo para GitHub

---

## Teoría

Este laboratorio consolida semana 4: **Cobra** para UX CLI, **JSON** persistencia, **I/O** atómico y **testing** table-driven. Escenario: startup productividad necesita herramienta offline-first para equipos pequeños — sin backend, archivo local como source of truth.

Arquitectura mínima: `cmd/tasks` commands; `internal/task` domain (Task, Status); `internal/store` FileStore con Read/Write atomic; `internal/app` use cases Add/List/Done/Delete. Separación permite test store y app sin CLI.

Modelo Task: ID (uuid o incremental), Title, Status (pending/done), CreatedAt RFC3339, optional DueDate puntero. Validación título no vacío, max length. IDs únicos — reject duplicates en add si policy.

Persistencia: single JSON array file; lock simple con sync.Mutex en process — suficiente CLI single-user. Atomic write pattern del día 1. Corrupt file → error claro sugiriendo backup.

Quality bar portfolio: README con demo asciinema o screenshots, Makefile (`build`, `test`, `lint`), golangci-lint clean, `-race` tests. Tag release v0.1.0 opcional.

Extensión futura: subcommand `export` CSV, config viper multi-file — fuera scope mínimo pero documenta en README roadmap.

El lab CLI debe persistir estado en JSON o SQLite según complejidad — SQLite simplifica queries de tareas filtradas sin servidor. Incluye comando `export` para backup y migración de datos.

UX CLI: mensajes de error accionables ('usa tareas add --title'), colores opcionales con fatih/color, y salida tabular con text/tabwriter para listados.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Proyecto equivalente a NestJS CLI script con commander + fs — aquí Cobra + encoding/json. Entrega portfolio similar a npm bin package pero single binary Go.

---

## Ejemplos

### Ejemplo 1: Task model

```go
type Task struct {
    ID        string    `json:"id"`
    Title     string    `json:"title"`
    Done      bool      `json:"done"`
    CreatedAt time.Time `json:"created_at"`
}
```

### Ejemplo 2: Store interface

```go
type Store interface {
    List(ctx context.Context) ([]Task, error)
    Save(ctx context.Context, tasks []Task) error
}
```

### Ejemplo 3: Cobra list

```go
var listCmd = &cobra.Command{
    Use: "list",
    RunE: func(cmd *cobra.Command, args []string) error {
        tasks, err := app.ListTasks(ctx)
        // print table
        return err
    },
}
```


---

## Buenas prácticas

1. Capas cmd / app / store
2. Atomic JSON writes
3. Table-driven tests app layer
4. README con install y usage
5. Exit codes documentados

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Todo en main.go | No testable | Extrae packages |
| Write sin atomic | Corrupt JSON | Rename pattern |
| Sin validación título | Datos basura | Validate en app |
| Tests sin temp dir | Pollution | t.TempDir() |

---

## Ejercicio guiado

Sigue spec del lab en cuerpo markdown — implementa por fases: domain, store, app, cobra, tests, README.

---

## Laboratorio

### L01 — CLI Gestión de Tareas

**Contexto:** Startup necesita CLI offline para gestionar tareas del sprint sin depender de SaaS externo.

**Requisitos:**
- Comandos: `add`, `list`, `done <id>`, `delete <id>`, `clear` (con confirm flag)
- Persistencia JSON en `--store` (default `~/.tasks.json`)
- Flags: `--verbose`, `--output table|json`

**Criterios de aceptación:**
- [ ] `go test ./... -race` pasa
- [ ] README con instalación `go install` y ejemplos
- [ ] Manejo errores archivo corrupto/ausente (crear vacío)
- [ ] Al menos 10 tests table-driven en app/store
- [ ] golangci-lint sin issues críticos


---

## Reto adicional

Añade filtros `list --status pending` y export CSV opcional.

---

## Recursos

- https://github.com/spf13/cobra
- https://go.dev/doc/tutorial/add-a-test
- https://github.com/golangci/golangci-lint

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Lab L01 en GitHub
- [ ] Tests -race verdes

**Siguiente:** [Día 21 — net/http](../../semana-05/dia-01/dia-01.md)
