# Día 04 — Control de flujo: if, switch, for, range

**Módulo:** 01 Fundamentos | **Semana:** 1 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Usar `if` con statement de inicialización
- Aplicar `switch` sin fall-through accidental
- Dominar `for` como único loop del lenguaje
- Iterar slices y maps con `range` de forma idiomática

---

## Teoría

Go deliberadamente tiene **un solo loop**: `for`. No existe `while` ni `do-while` como keywords; expresas ambos con variantes de `for`. Esto reduce la superficie del lenguaje y hace el código más uniforme en code reviews — algo que apreciarás cuando mantengas servicios con decenas de handlers.

El `if` en Go admite un **statement de inicialización** antes de la condición: `if err := do(); err != nil { ... }`. El scope de variables declaradas ahí se limita al bloque if/else. Este patrón es omnipresente en manejo de errores y evita variables temporales que contaminan el resto de la función — equivalente mental a `try` compacto pero explícito.

`switch` evalúa casos top-down y **no hace fall-through** por defecto (a diferencia de C/JavaScript clásico). Cada case termina con break implícito. Puedes usar expresiones sin paréntesis y agrupar casos: `case 1, 2, 3:`. `switch` sin expresión actúa como if-else limpio sobre condiciones booleanas — muy usado en HTTP routers para métodos y status.

`for` soporta cuatro formas: clásico `for i := 0; i < n; i++`, while-style `for cond`, infinito `for {}`, y range `for k, v := range colección`. En backend, `range` sobre slices es el 80% de iteraciones; sobre maps recuerda que el orden **no está garantizado** — no dependas de orden al serializar respuestas deterministas sin ordenar keys.

Con `range`, el índice es el primer valor y una **copia** del elemento el segundo. Modificar el valor en range no altera el slice subyacente si es tipo por valor — usa índice `s[i]` para mutar. Para structs grandes, el copy en range tiene coste; algunos loops usan índice explícito por performance.

Control de flujo en handlers: valida input temprano (guard clauses), retorna 400/422 antes de tocar DB, y mantén nesting ≤ 2 niveles. En NestJS usas pipes/guards; en Go el equivalente inicial es validación manual o middleware antes del handler core.

---

## Comparación con TypeScript

No hay `for..of` vs `for..in` — `range` cubre ambos casos según tipo. `switch(true)` de TS ≈ `switch` sin tag. Ternary `cond ? a : b` no existe: usa if/else pequeño o función helper. `break`/`continue` funcionan; `break` en switch no es necesario. No hay `foreach` sobre objetos — maps sí, structs no sin reflexión.

---

## Ejemplos

### Ejemplo 1: If con inicialización

```go
if user, err := repo.Find(id); err != nil {
    return err
} else if !user.Active {
    return ErrInactive
}
```

### Ejemplo 2: Switch HTTP method

```go
switch r.Method {
case http.MethodGet:
    handleGet(w, r)
case http.MethodPost:
    handlePost(w, r)
default:
    http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
}
```

### Ejemplo 3: For y range

```go
nums := []int{10, 20, 30}
total := 0
for i, v := range nums {
    total += v
    _ = i
}
for k, v := range map[string]int{"a": 1} {
    fmt.Println(k, v)
}
```


---

## Buenas prácticas

1. Prefiere early return sobre else anidados
2. Usa `switch` para ramas múltiples sobre mismo valor
3. No uses `for {}` sin `break`, `return` o select con context
4. Ordena keys de maps antes de iterar si necesitas output estable
5. Documenta intención cuando el loop no es sobre colección (retry loops)

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Off-by-one en slices | Confundir len vs índice final | Recuerda: índices 0..len-1 |
| Modificar map durante range | Comportamiento indefinido | Copia keys o usa nuevo map |
| Variable loop en goroutine | Captura incorrecta | Pasa copia al closure |
| Switch sin default en API | 500 silenciosos | Siempre maneja caso default |

---

## Ejercicio guiado

1. CLI que lee subcomando: `stats`, `filter`, `help`.
2. `stats` calcula min/max/avg de números en args.
3. `filter` usa switch para `--gt`, `--lt`, `--eq`.
4. Usa range y evita anidar más de 2 ifs.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa FizzBuzz con switch (no if encadenados) y benchmark mental de legibilidad vs TS.

---

## Recursos

- https://go.dev/tour/flowcontrol/1
- https://go.dev/ref/spec#For_statements
- https://go.dev/doc/effective_go#for

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Domino las 4 formas de for
- [ ] Uso if con short statement

**Siguiente:** [Día 05 — Arrays, slices y maps](../dia-05/dia-05.md)
