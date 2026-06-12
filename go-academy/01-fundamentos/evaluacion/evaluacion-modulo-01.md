# Evaluación Módulo 01 — Fundamentos

## Examen teórico (10 preguntas abiertas)

Responde por escrito (500+ palabras total). Sin copiar/pegar de documentación.

1. Explica la diferencia entre `var`, `:=` y `const`. ¿Cuándo usarías cada uno en un servicio backend?

2. ¿Qué son zero values y por qué Go los garantiza? Compara con `undefined` en JavaScript.

3. Describe el patrón de retorno múltiple `(result, error)`. ¿Por qué Go no usa excepciones?

4. ¿Cuál es la diferencia entre array y slice? ¿Por qué los arrays son raramente usados directamente?

5. Explica interfaces implícitas (duck typing). ¿Cómo se compara con interfaces TypeScript?

6. ¿Qué es un receiver en un método? Diferencia value receiver vs pointer receiver con un ejemplo de dominio.

7. Describe `errors.Is`, `errors.As` y error wrapping con `%w`. ¿Por qué importan en capas de aplicación?

8. ¿Cómo funciona la visibilidad exportada/no exportada en Go? Equivalente en TypeScript/NestJS.

9. Explica table-driven tests. ¿Por qué son idiomáticos en Go?

10. Describe la estructura de un módulo Go con `go.mod`. ¿Qué relación tiene con `package.json`?

---

## Examen práctico — Laboratorio L01 CLI Tareas

**Tiempo:** 120 minutos | **Sin consulta de solución**

### Contexto empresarial

Startup de productividad necesita CLI cross-platform para gestionar tareas desde terminal y scripts CI.

### Requerimientos funcionales

- `tasks add "titulo" [--priority high|medium|low]`
- `tasks list [--status pending|done] [--priority]`
- `tasks done <id>`
- `tasks delete <id>`
- Persistencia JSON en `~/.tasks/tasks.json`

### Requerimientos técnicos

- Cobra para comandos
- Package `internal/` con domain, storage
- Tests table-driven (≥5 casos)
- `go vet` y `go test ./...` sin errores
- README con instalación y ejemplos

### Criterios de aceptación

- [ ] CRUD completo funcional
- [ ] Datos persisten entre ejecuciones
- [ ] IDs únicos autoincrementales
- [ ] Manejo de errores (archivo corrupto, ID inexistente)
- [ ] Coverage ≥ 70%

---

## Solución esperada (estructura)

```
tasks-cli/
├── cmd/tasks/main.go
├── internal/
│   ├── domain/task.go
│   ├── domain/task_test.go
│   └── storage/json_store.go
├── go.mod
└── README.md
```

La solución completa de referencia se revisa en modo mentor — no consultar antes de intentar.

---

## Rúbrica

| Criterio | Excelente (9-10) | Bueno (7-8) | Regular (5-6) | Deficiente (1-4) |
|----------|------------------|-------------|-----------------|------------------|
| **Funcionalidad** | CRUD + edge cases | CRUD completo | Parcial, bugs menores | No funciona |
| **Arquitectura** | Domain/storage separados | Separación clara | Todo en main | Sin estructura |
| **Errores** | Wrapping + mensajes claros | Manejo básico correcto | Algunos ignorados | Panics/ignorados |
| **Testing** | ≥80% coverage, edge cases | ≥70%, casos principales | Tests mínimos | Sin tests |
| **Idiomático Go** | Effective Go completo | Convenciones OK | Estilo JS/TS | No idiomático |
| **CLI/UX** | Cobra + help + flags | Cobra funcional | Flags básicos | Sin CLI real |

**Aprobación:** Promedio ≥ 7 (Bueno) en todos los criterios.

**Para entregar:** Usa [feedback-template.md](../../templates/feedback-template.md) con mensaje "Completé el laboratorio L01 CLI Tareas".
