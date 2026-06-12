# Semana 01 — Contenido para Marca Personal

**Tema:** Instalación, sintaxis, variables, funciones, control de flujo, slices/maps

---

## Publicación LinkedIn

```
🚀 Semana 1 de mi journey: de NestJS a Go Senior

Esta semana cerré el módulo de fundamentos iniciales:
• Go modules vs package.json — el lockfile que sí commiteas
• Zero values: adiós undefined
• (result, error) en lugar de try/catch
• Slices: el Array dinámico que Node no tuvo nativo

Lo que más me sorprendió viniendo de TypeScript:
Go NO compila si declaras una variable y no la usas.
Al principio frustrante. Después: menos bugs en PR.

Snippet del día:
```go
result, err := dividir(10, 2)
if err != nil {
    return fmt.Errorf("operación falló: %w", err)
}
```

Próxima semana: structs, interfaces implícitas y el famoso duck typing.

¿Vienes de Node/Nest y estás evaluando Go? Cuéntame 👇

#golang #backend #nestjs #learning #softwareengineering
```

---

## Artículo Medium — Outline

**Título:** "De package.json a go.mod: Guía para backend engineers que migran a Go"

1. **Hook:** Por qué migré mi mentalidad de npm a Go modules
2. **package.json vs go.mod** — tabla comparativa
3. **Zero values** — el fin de undefined
4. **Errores como valores** — patrón (T, error)
5. **Toolchain** — go fmt, go vet, gopls vs tsserver
6. **Conclusión** — Go no es TS compilado; es otro paradigma
7. **CTA:** Sigue la serie Go Academy

---

## Twitter/X

```
Hilo 🧵 — Semana 1 aprendiendo Go desde NestJS

1/ go mod init = npm init, pero tu module path es una URL git

2/ En TS: let x; // undefined
   En Go: var x int // 0 siempre

3/ No hay try/catch. Hay if err != nil { }
   Y es IDIOMÁTICO, no feo.

4/ go fmt formatea TODO el ecosistema igual.
   Prettier pelea → Go consenso universal

5/ Recurso: tour.go.dev — hazlo completo esta semana

# golang #backend #100DaysOfCode
```

---

## Guion video (75s)

```
[0-5s]  "En TypeScript exportas con export. En Go... solo pones mayúscula."
[5-15s] Mostrar código TS vs Go lado a lado
[15-35s] Demo: go mod init, hello world, go run
[35-55s] "El compilador es tu linter más estricto"
[55-70s] Mostrar error "declared and not used"
[70-75s] "Sígueme — semana 2: interfaces sin implements"
```

---

## Carrusel (7 slides)

| # | Título | Contenido |
|---|--------|-----------|
| 1 | Go Semana 1 | De NestJS a Go en 5 días |
| 2 | El mito | "Go es TypeScript compilado" ❌ |
| 3 | go.mod | = package.json + lockfile |
| 4 | Zero values | No más undefined |
| 5 | Errores | if err != nil { } |
| 6 | go fmt | Un estilo para gobernarlos a todos |
| 7 | Próximo | Interfaces implícitas → Follow |

---

**Estado:** [ ] Publicado LinkedIn [ ] Medium [ ] X [ ] Video [ ] Carrusel
