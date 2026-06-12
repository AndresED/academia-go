# Día 12 — Paquetes/visibilidad

**Módulo:** 01 Fundamentos | **Semana:** 3 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Organizar código en paquetes por responsabilidad y bounded context
- Aplicar reglas de exportación por capitalización
- Evitar import cycles con interfaces y package layout
- Estructurar módulos Go con go.mod y internal/

---

## Teoría

Un **paquete** agrupa archivos `.go` en mismo directorio con `package foo` idéntico. Es la unidad de compilación, visibilidad y reutilización — no hay `public/private` keywords. Identificadores **exportados** (MixedCaps) son accesibles desde otros paquetes; **no exportados** (camelCase) son API interna del paquete. En NestJS `@Module` exporta providers; en Go exportas tipos y funciones por nombre.

Layout estándar backend: `cmd/api/main.go` (entrypoint), `internal/` (código privado al módulo — el compilador **prohíbe** imports externos a internal), `pkg/` solo si librería reutilizable real. `domain/`, `application/`, `infrastructure/` reflejan hexagonal. Evita `utils` catch-all — prefiere nombres de capacidad (`validation`, `httpx`).

**Import cycles** son error de compilación: A importa B, B importa A. Soluciones: (1) interfaces en paquete consumidor o domain, (2) extraer tipos compartidos a tercer paquete mínimo, (3) invertir dependencia. En TS a veces cycles pasan con barrel files; Go es estricto — diseña dependencias unidireccionales desde el inicio.

`go.mod` define module path (`github.com/org/service`). Imports usan module path + paquete. **Versionado**: consumidores importan semver tags. `replace` en go.mod para desarrollo local. Workspaces (`go.work`) en monorepos — similar a NX pero nativo del toolchain.

Init functions `func init()` en paquete corren al import — evita lógica pesada o side effects ocultos. Prefer bootstrap explícito en `main`. Variables package-level con config — cuidado con tests paralelos mutando estado global. Inyecta deps via constructors en lugar de singletons globales.

Testing: `_test.go` en mismo paquete (`package foo`) accede a unexported; `package foo_test` es test externo (black-box). Usa internal para encapsular lo que no quieres que nadie importe — más fuerte que convención en TS.

Documentación de paquete: el comentario antes de `package foo` aparece en `go doc` y pkg.go.dev — describe propósito y fronteras. En monorepos NX documentas con README; en Go cada paquete exportado merece doc comment de una línea mínimo (`// Package user provides domain types for identity`).

---

## Comparación con TypeScript

package ≈ module Nest sin decorator — folder + export por nombre. `internal/` no tiene equivalente directo — usa libs privadas NX. Import cycle TS a veces tolerado — Go no compila. Barrel `index.ts` → evita re-export masivo; importa paquete concreto.

---

## Ejemplos

### Ejemplo 1: Exportación

```go
// user/service.go — package user
type Service struct { repo Repository } // exportado
func (s *Service) Create(...) {}           // exportado
func normalizeEmail(s string) string {}    // privado
```

### Ejemplo 2: internal layout

```go
// go.mod: module github.com/acme/api
// Solo github.com/acme/api/internal/* importable desde este module
```

### Ejemplo 3: Interface anti-cycle

```go
// domain/order.go — interface OrderReader
// infra/postgres/order_repo.go — implementa
// application — importa domain, no infra desde domain
```


---

## Buenas prácticas

1. Paquetes pequeños con nombre claro — una responsabilidad
2. Usa internal/ para código no público del módulo
3. Interfaces en domain/application; adapters en infra
4. Evita init() con lógica de negocio
5. Documenta paquetes exportados con doc comment en primera línea

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| import cycle not allowed | Deps circulares | Interfaces + invertir deps |
| Cannot refer to unexported | Acceso cross-package | Exporta o mueve código |
| Paquete utils gigante | Acoplamiento | Divide por dominio/capacidad |
| Importar internal externo | Compile error | Expón API pública en pkg/ |

---

## Ejercicio guiado

1. Módulo `go-academy-w3d2` con cmd/, internal/domain, internal/app, internal/infra.
2. domain define User + Repository interface.
3. infra/memory implementa repo.
4. app/service usa interface — main wiring.
5. Verifica `go build ./...` sin cycles.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Refactoriza paquete monolítico `main` a 4 paquetes sin cycles — documenta grafo deps en README.

---

## Recursos

- https://go.dev/doc/modules/layout
- https://go.dev/doc/effective_go#names
- https://go.dev/ref/spec#Package_clause

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Layout cmd/internal/domain claro
- [ ] Sin import cycles

**Siguiente:** [Día 13 — Testing básico](../dia-03/dia-03.md)
