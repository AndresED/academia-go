# Día 10 — Interface composition

**Módulo:** 01 Fundamentos | **Semana:** 2 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Componer interfaces grandes desde interfaces pequeñas
- Usar embedding de interfaces para extensión
- Aplicar composición en contratos io.* y stdlib
- Diseñar ports compuestos en arquitectura hexagonal

---

## Teoría

**Interface composition** une interfaces embebiendo una dentro de otra: `type ReadWriter interface { io.Reader; io.Writer }`. El tipo concreto debe implementar la unión de métodos. No hay herencia — es agregación de contratos. En TypeScript intersectas tipos (`A & B`); en Go la composición es nominal por nombre de interface compuesta pero satisfaction sigue siendo implícita.

La stdlib es el mejor ejemplo: `io.ReadCloser`, `http.Handler`, `json.Marshaler`. Estudiar `io` package enseña a diseñar ecosistemas extensibles. Para backend, compón `Repository` desde `Reader`, `Writer`, `Deleter` si distintos adapters implementan subsets — un monolito Postgres implementa las tres; un cache read-only solo `Reader`.

**Embedding interfaces** en structs delega métodos: `type LoggingHandler struct { http.Handler }` — `LoggingHandler` puede override `ServeHTTP` y llamar `h.Handler.ServeHTTP`. Patrón decorator sin clases abstractas. Middleware HTTP en Go es literalmente composición de `Handler` interfaces envolviendo el siguiente.

En **hexagonal architecture**, ports compuestos evitan fat interfaces: `type UserQuery interface { GetByID(...); List(...) }` y `type UserCommand interface { Create(...); Update(...) }` — CQRS light sin framework. Handlers dependen de la interface mínima; wiring inyecta implementación concreta que satisface ambas si aplica.

Versionado de interfaces: añadir métodos es **breaking change** para implementadores externos. Preferir nuevas interfaces (`UserReaderV2`) o embedding con interface nueva. En protobuf/gRPC el versionado es por package/service; en Go puro documenta deprecations y migra adapters gradualmente.

Generics e interfaces conviven: `func Map[T any](s []T, fn func(T) T)` usa generics; `func Copy(dst io.Writer, src io.Reader)` usa interfaces por comportamiento. Elige generics para algoritmos sobre tipos homogéneos; interfaces para IO, storage, clock, random — dependencias que mockeas en tests.

Verificación en compile-time: la línea `var _ io.ReadWriter = (*MyType)(nil)` falla build si falta un método — útil en code review y CI. En equipos Nest/TS a veces dependes de tests para detectar interfaces no implementadas; Go te da feedback inmediato en el compilador, lo que acelera refactors grandes en monolitos modulares.

---

## Comparación con TypeScript

`interface ReadWrite extends Read, Write` ≈ embedding interfaces. Intersection types TS ≈ interface compuesta Go. Decorator pattern Nest `@Injectable()` wrapping ≈ struct embedding Handler. No multiple inheritance — solo composición. Breaking changes al añadir métodos — como añadir método abstracto a clase base.

---

## Ejemplos

### Ejemplo 1: Composición io style

```go
type Store interface {
    io.Reader
    io.Writer
    io.Closer
}
```

### Ejemplo 2: Decorator handler

```go
type LoggingMiddleware struct {
    next http.Handler
    log  *slog.Logger
}

func (m LoggingMiddleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    m.log.Info("request", "path", r.URL.Path)
    m.next.ServeHTTP(w, r)
}
```

### Ejemplo 3: Ports segregados

```go
type OrderQuery interface {
    GetByID(ctx context.Context, id string) (Order, error)
}
type OrderCommand interface {
    Save(ctx context.Context, o Order) error
}
```


---

## Buenas prácticas

1. Compón interfaces pequeñas en lugar de crear monolitos
2. Usa embedding para decorators y middleware
3. Segrega read/write en ports cuando escala o permisos difieren
4. Verifica implementaciones con assignment compile-time
5. Documenta qué sub-interfaces son opcionales para adapters parciales

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Type does not implement interface | Faltan métodos de alguna embedded | Implementa unión completa o reduce interface |
| Embedding interface nil | Delegación a interface no seteada | Constructor exige dependencia |
| Interface compuesta innecesaria | YAGNI — solo un consumer | Define interface mínima |
| Breaking change silencioso | Nuevo método en interface pública | Nueva interface versionada |

---

## Ejercicio guiado

1. Crea `Cache` interface (Get/Set/Delete).
2. Compón `ReadThroughCache` embebiendo `Store` + `Cache`.
3. Fake in-memory implementando ambos.
4. Test que verifica decorator invalida cache en Write.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa middleware chain `Chain(h http.Handler, m ...func(http.Handler) http.Handler)` — estilo Gin/Nest.

---

## Recursos

- https://pkg.go.dev/io
- https://go.dev/doc/effective_go#embedding
- https://go.dev/wiki/InterfaceSlice

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Compongo interfaces sin inflarlas
- [ ] Implementé un decorator con embedding

**Siguiente:** [Día 11 — Errores idiomáticos](../../semana-03/dia-01/dia-01.md)
