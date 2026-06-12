# Día 03 — Funciones y valores de retorno múltiples

**Módulo:** 01 Fundamentos | **Semana:** 1 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Definir funciones con uno y múltiples valores de retorno
- Usar named returns con moderación
- Implementar funciones variádicas y funciones como valores
- Aplicar el patrón `(T, error)` como estándar de la industria

---

## Teoría

Las funciones son ciudadanos de primera clase en Go, pero con reglas simples: no hay overloading (dos funciones con mismo nombre y distintos parámetros), no hay valores por defecto en parámetros, y la visibilidad se controla por capitalización del nombre. En un servicio NestJS delegas en métodos de servicio; en Go el equivalente son funciones libres o métodos sobre structs — ambos conviven en el mismo paquete.

El patrón **múltiple return** es idiomático y omnipresente: `(resultado, error)`. No hay excepciones; los errores viajan como valores. Esto obliga al llamador a decidir qué hacer en cada sitio — incómodo al principio, pero explícito y trazable. En handlers HTTP traducirás `error` a status codes; en use cases propagarás o enriquecerás con contexto.

**Named return values** (`func f() (n int, err error)`) habilitan `naked return`, pero el estilo effective Go recomienda usarlos solo en funciones cortas donde mejoran legibilidad (p.ej. defer que modifica un `err` nombrado). En código de producción evita returns desnudos en funciones largas — dificultan el seguimiento del flujo.

Las **funciones variádicas** (`func Log(msg string, fields ...any)`) empaquetan argumentos en slice. `fmt.Printf` y muchos loggers las usan. Internamente `fields` es `[]any`; puedes pasar un slice existente con `logger.Info("evt", fields...)`.

Las funciones son **valores**: puedes asignarlas a variables, pasarlas como argumentos y retornarlas. Esto reemplaza muchos callbacks de TS sin clases. Middleware HTTP en `net/http` es literalmente `func(http.Handler) http.Handler`. Closures capturan variables del scope externo — cuidado con variables de loop en goroutines (tema de concurrencia posterior).

Organización: funciones pequeñas, una responsabilidad, nombres verbales (`ParseUser`, `ValidateToken`). Si una función supera ~40 líneas en dominio, considera extraer helpers privados. En tests, table-driven tests llamarán las mismas funciones con distintos inputs.

En capas de aplicación hexagonal, las funciones puras del dominio no reciben `context.Context` ni dependencias de infra — solo datos. Los adaptadores HTTP traducen `*http.Request` a inputs de use case y mapean `(T, error)` a JSON + status. Este flujo reemplaza el pipeline de pipes/interceptors de Nest con composición explícita de funciones y structs de dependencias inyectadas manualmente o con Wire.

---

## Comparación con TypeScript

TS usa `throw`/`try/catch`; Go usa `(T, error)`. Equivalente a `function f(): [User, Error]` pero obligatorio manejar el error. No hay default params: usa options struct o functional options pattern. Arrow functions existen como closures anónimas `func(x int) int { return x * 2 }`. Generics en Go 1.18+ permiten `func Map[T, U any](...)`, pero mucha stdlib sigue siendo no genérica.

---

## Ejemplos

### Ejemplo 1: Patrón resultado + error

```go
package main

import (
    "errors"
    "fmt"
)

func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("división por cero")
    }
    return a / b, nil
}

func main() {
    r, err := dividir(10, 2)
    if err != nil {
        fmt.Println("error:", err)
        return
    }
    fmt.Println("resultado:", r)
}
```

### Ejemplo 2: Variádica

```go
package main

import "fmt"

func sumar(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

func main() {
    fmt.Println(sumar(1, 2, 3, 4))
}
```

### Ejemplo 3: Función como valor (middleware style)

```go
package main

import "fmt"

func aplicar(x int, fn func(int) int) int {
    return fn(x)
}

func main() {
    doble := func(n int) int { return n * 2 }
    fmt.Println(aplicar(21, doble))
}
```


---

## Buenas prácticas

1. Retorna `error` como último valor de retorno — convención universal
2. Evita naked returns en funciones largas
3. Nombre de funciones exportadas: verbo + objeto (`CreateUser`, no `UserCreate`)
4. No ignores el error: `_` solo cuando tienes razón documentada
5. Prefiere early return sobre nesting profundo de ifs

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Retornar sin chequear error upstream | Propagación rota | Siempre `if err != nil { return ..., err }` |
| Mezclar orden de returns | Confusión en call sites | Mantén `(T, error)` consistente |
| Closure captura variable de loop | Todos ven último valor | Copia con `v := v` antes del closure |
| Función demasiado genérica con `any` | Pierdes type safety | Usa generics o interfaces acotadas |

---

## Ejercicio guiado

1. Crea paquete `calc` con `Divide`, `Mod`, `SafeDiv` (retorna 0 si error).
2. En `main`, lee dos números desde flags y muestra resultados.
3. Implementa `ApplyOps(nums []int, ops ...func(int) int) []int`.
4. Tests: tabla con casos válidos e inválidos.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa mini pipeline `ParseInt -> ValidatePositive -> Double` componiendo funciones sin librerías externas.

---

## Recursos

- https://go.dev/tour/basics/4
- https://go.dev/doc/effective_go#functions
- https://go.dev/blog/error-handling-and-go

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Domino patrón (T, error)
- [ ] Escribí al menos una variádica

**Siguiente:** [Día 04 — Control de flujo: if, switch, for, range](../dia-04/dia-04.md)
