# Día 49 — Mutex y WaitGroup

**Módulo:** 04 Concurrencia | **Semana:** 10 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Proteger estado compartido con sync.Mutex y sync.RWMutex
- Coordinar finalización de goroutines con sync.WaitGroup
- Usar sync.Once y sync.Map cuando correspondan
- Elegir mutex vs channel según el problema

---

## Teoría

**sync.Mutex** exclusión mutua: `mu.Lock(); defer mu.Unlock()` protege sección crítica. **RWMutex** permite múltiples lectores o un escritor — ideal caches read-heavy. Mutex no es reentrant — mismo goroutine double Lock deadlock. Usa `defer Unlock` siempre, incluso en return temprano.

**WaitGroup** cuenta goroutines: `wg.Add(1)` antes de `go`, `defer wg.Done()` al inicio de worker, `wg.Wait()` en main. Add debe ocurrir antes de lanzar goroutine o bajo otro lock — race si Add concurrente mal ubicado. WaitGroup no reusable tras Wait en versiones antiguas — crea nuevo si necesitas otra ronda.

**sync.Once** garantiza ejecución única — singleton lazy init, registro drivers. **sync.Map** concurrent map optimizada para casos específicos (read-mostly, disjoint keys); para map general + mutex suele ser más claro y tipado.

Mutex vs channel: mutex para estado compartido corto (contador, cache entry); channel para transferir trabajo y ownership. Mezclar ambos en mismo flujo complica — elige un estilo por subsistema. errgroup + mutex para resultado agregado es patrón común.

Copy mutex: `sync.Mutex` no debe copiarse — embed en struct y pasa puntero. `go vet` detecta copylocks. RWMutex starvation: escritores pueden esperar — acceptable mayoría APIs.

Testing mutex: `-race` obligatorio. Deadlock detector del runtime si Lock olvidado. Benchmark RWMutex vs Mutex si read ratio alto. En NestJS no hay mutex — single-threaded event loop; Go concurrente requiere disciplina explícita.

`sync.RWMutex` para read-heavy caches; `sync.Map` solo en casos específicos documentados. Prefer channels cuando ownership transfer es claro; mutex para estado compartido simple.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

---

## Comparación con TypeScript

TS no mutex en app code — single thread event loop. Worker threads compartidos usan locks OS. Java synchronized ≈ Mutex. ReadWriteLock Java ≈ RWMutex. WaitGroup no tiene equivalente directo — Promise.allSettled parcial.

---

## Ejemplos

### Ejemplo 1: Mutex counter

```go
type SafeCounter struct {
    mu sync.Mutex
    n  int
}

func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.n++
}
```

### Ejemplo 2: WaitGroup

```go
var wg sync.WaitGroup
for i := 0; i < 10; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        work()
    }()
}
wg.Wait()
```

### Ejemplo 3: RWMutex cache

```go
type Cache struct {
    mu sync.RWMutex
    m  map[string]string
}

func (c *Cache) Get(k string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.m[k]
    return v, ok
}
```


---

## Buenas prácticas

1. defer mu.Unlock inmediatamente tras Lock
2. RWMutex solo si lecturas dominan y perfil lo justifica
3. WaitGroup.Add antes de go, Done en defer worker
4. No copies structs con mutex embebido
5. Corre -race en CI siempre

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Unlock sin Lock | Panic | Pair Lock/Unlock |
| wg.Add en goroutine | Race con Wait | Add en caller |
| Mutex copy | vet copylocks | Pasa puntero al struct |
| Lock orden invertido | Deadlock AB-BA | Orden global locks |

---

## Ejercicio guiado

1. Cache in-memory thread-safe con RWMutex.
2. 10 goroutines leen, 2 escriben — test -race.
3. Benchmark Get con/ sin RWMutex.
4. Documenta por qué no sync.Map.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Refactoriza contador global a struct con mutex y demuestra race sin -race fallando lógicamente.

---

## Recursos

- https://pkg.go.dev/sync
- https://go.dev/doc/effective_go#mutexes
- https://go.dev/blog/race-detector

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Mutex + defer Unlock
- [ ] WaitGroup patrón correcto

**Siguiente:** [Día 50 — Race detector](../dia-05/dia-05.md)
