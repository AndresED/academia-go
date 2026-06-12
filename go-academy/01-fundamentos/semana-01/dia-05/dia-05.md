# Día 05 — Arrays, slices y maps

**Módulo:** 01 Fundamentos | **Semana:** 1 | **Día:** 5

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Diferenciar arrays de slices y cuándo usar cada uno
- Crear y mutar slices con `make`, `append`, `copy`
- Operar maps de forma segura (existencia, delete, iteración)
- Entender backing array y efectos de `append` en capacidad

---

## Teoría

En Go, **arrays** tienen tamaño fijo parte del tipo: `[5]int` y `[10]int` son tipos distintos. Rara vez los usas directamente en backend; aparecen en buffers fijos o interop. Lo que usas a diario son **slices**: vistas dinámicas sobre un array subyacente con length y capacity.

Un slice es un descriptor `(pointer, len, cap)`. `make([]T, len, cap)` reserva backing array; `append` puede reasignar si `len == cap` — **siempre captura el slice retornado**: `s = append(s, x)`. Ignorar el return es bug clásico. `copy(dst, src)` copia elementos mínimos entre lengths — útil para duplicar sin compartir backing.

Slices compartidos pueden sorprender: sub-slicing `s[1:3]` comparte array con `s`. Mutar un elemento visible en ambos. Para aislar, copia explícita. En APIs que retornan datos internos, retorna copia o congelado inmutable según contrato — similar a no exponer arrays mutables desde servicios Nest.

**Maps** son hash tables reference type. Zero value `nil` — leer OK, escribir **panic**. Inicializa con `make(map[K]V)` o literal `map[string]int{}`. Comma-ok idiom: `v, ok := m[k]` distingue ausencia de zero value. `delete(m, k)` es seguro aunque no exista.

Complejidad: append amortizado O(1), map ops O(1) promedio. Para orden estable de keys, extrae y ordena keys (`slices.Sort` en Go 1.21+). En JSON unmarshaling, `map[string]any` es escape hatch como `Record<string, unknown>` en TS.

Patrones backend: slice de DTOs para listados, map para índices en memoria (`map[uuid]User`), set como `map[T]struct{}` por tamaño cero de struct vacío. Evita maps concurrentes sin mutex — ver semana de concurrencia.

Al diseñar repositorios in-memory para tests de integración, combina slice (orden de inserción) con map (lookup por ID). Al serializar listados paginados, trabaja sobre sub-slices `items[offset:offset+limit]` sin copiar todo el dataset — el mismo patrón que paginación en TypeORM pero con control manual de índices y límites en memoria o en queries SQL posteriores.

---

## Comparación con TypeScript

Array TS `number[]` ≈ slice Go `[]int`. `Record<K,V>` ≈ `map[K]V`. Spread `[...a, x]` ≈ `append`. No hay `.map/.filter` chain nativo — loops o `slices`/`maps` packages. `Map.get` con undefined ≈ comma-ok. Length de slice es `.len` property en TS vs `len(s)` función.

---

## Ejemplos

### Ejemplo 1: Append y capacity

```go
s := make([]int, 0, 2)
s = append(s, 1, 2)
s = append(s, 3) // puede reallocar
fmt.Println(len(s), cap(s))
```

### Ejemplo 2: Map comma-ok

```go
users := map[string]int{"a": 1}
if v, ok := users["b"]; ok {
    fmt.Println(v)
} else {
    fmt.Println("no existe")
}
```

### Ejemplo 3: Set con struct{}

```go
seen := make(map[string]struct{})
seen["x"] = struct{}{}
if _, ok := seen["x"]; ok {
    fmt.Println("duplicado")
}
```


---

## Buenas prácticas

1. Preasigna cap si conoces tamaño final (`make([]T, 0, n)`)
2. Siempre reasigna resultado de append
3. Usa comma-ok al leer maps críticos
4. No uses map como lista ordenada
5. Considera `slices.Clone` para copias defensivas (Go 1.21+)

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| append sin asignar | Slice no crece en caller | `s = append(s, v)` |
| Escribir en map nil | panic | Inicializa con make o literal |
| Comparar slices con == | Solo si mismos elementos | Usa `slices.Equal` |
| Subslice comparte memoria | Mutaciones inesperadas | Copia si exportas datos |

---

## Ejercicio guiado

1. Inventario: struct `Product` con SKU, qty, price.
2. Slice de productos + map SKU→índice para lookup O(1).
3. Operaciones: Add, Remove, List, TotalValue.
4. Test table-driven para Add duplicado y Remove inexistente.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa deduplicación preservando orden con slice + map set.

---

## Recursos

- https://go.dev/blog/slices-intro
- https://go.dev/blog/maps
- https://pkg.go.dev/slices

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Explico array vs slice
- [ ] Uso comma-ok en maps

**Siguiente:** [Día 06 — Structs](../../semana-02/dia-01/dia-01.md)
