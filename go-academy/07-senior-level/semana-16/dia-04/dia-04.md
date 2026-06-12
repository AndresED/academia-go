# Día 79 — Escape analysis

**Módulo:** 07 Senior Level | **Semana:** 16 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Entender cuándo variables escapan al heap
- Usar go build -gcflags=-m para diagnosticar
- Reducir escapes en hot paths
- Relacionar con alloc patterns en TypeScript

---

## Teoría

**Escape analysis** del compilador decide si variable vive stack o heap: si puntero sobrevive función (return, closure, send a channel global), **escapa**. `go build -gcflags='-m -m'` loguea escapes — herramienta optimización.

Stack allocation es barato (free al retornar frame); heap trigger GC. Hot path que alloca por request suma presión — objetivo: mantener temporales en stack cuando seguro.

Patrones escape: `return &local` escapa local; `fmt.Sprintf` a interface{} a veces escapa; slice que crece y se retorna escapa backing array. `strings.Builder` en stack si no se retorna puntero interno.

No fuerces micro-optimización prematura — `-gcflags=-m` en función específica tras bench/pprof identificar alloc.

TypeScript objetos siempre heap V8 — Go ofrece stack value semantics únicas.

Inlining interactúa: funciones pequeñas inlineadas pueden eliminar alloc intermedios.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging.

Seguridad: nunca loguees tokens, PAN ni PII; valida toda entrada en el borde. Rate limiting y auth en rutas sensibles son obligatorios antes de exponer servicios a internet.

Operación: define runbooks para deploy, rollback y incident response. Incluye dashboards mínimos y alertas accionables; un servicio observable reduce MTTR cuando el patrón falla bajo carga real.

Diseña para evolución: interfaces pequeñas, contratos versionados y migraciones reversibles. El código Go idiomático favorece claridad explícita sobre magia — coherente con Clean Architecture de semanas previas.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo.

---

## Comparación con TypeScript

TS objects heap siempre. Go value structs stack posible. `-gcflags=-m` no tiene equivalente TS — usa benchmem.

---

## Ejemplos

### Ejemplo 1: Escape ejemplo

```go
func NewID() *string {
    s := "abc" // escapes to heap
    return &s
}

func NewIDValue() string {
    s := "abc" // stays stack
    return s
}
```

### Ejemplo 2: Build -m

```go
go build -gcflags='-m' ./...
# ./x.go:10:6: moved to heap: s
```

### Ejemplo 3: No escape slice

```go
func sum(nums []int) int {
    total := 0 // stack
    for _, n := range nums {
        total += n
    }
    return total
}
```


---

## Buenas prácticas

1. -gcflags=-m en hotspots
2. Retornar values si posible
3. Evitar punteros innecesarios
4. Medir benchmem tras cambio
5. No optimizar sin evidencia

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Return &local siempre | Heap alloc | Return value o pool |
| Interface boxing | Escape hidden | Generics concrete |
| Global pointer | Siempre heap | Pasar por channel scoped |
| Optimizar todo con -m | Tiempo perdido | Hot paths solo |

---

## Ejercicio guiado

1. Identifica 3 funciones hot con -m.
2. Refactor una para menos escape.
3. benchmem valida.
4. Documenta trade-offs legibilidad.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Analiza escape en handler JSON response path completo.

---

## Recursos

- https://go.dev/doc/faq#stack_or_heap
- https://www.ardanlabs.com/blog/2017/05/language-mechanics-on-escape-analysis.html
- https://go.dev/src/cmd/compile/internal/escape/escape.go

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Escape analysis con -m
- [ ] Mejora benchmem demostrada

**Siguiente:** [Día 80 — Memory optimization](../dia-05/dia-05.md)
