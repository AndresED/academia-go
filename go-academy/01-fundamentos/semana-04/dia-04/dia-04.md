# Día 19 — Cobra CLI

**Módulo:** 01 Fundamentos | **Semana:** 4 | **Día:** 4

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Estructurar CLI con cobra.Command tree
- Configurar persistent flags y subcommands
- Integrar viper para config opcional
- Generar completions y documentación CLI

---

## Teoría

**Cobra** (spf13) es framework CLI de facto en Go — usado por kubectl, hugo, gh. `rootCmd` + `AddCommand` children. Each command: `RunE func(cmd, args) error` — errores propagados a `Execute()` exit code.

**PersistentFlags** heredados (e.g. `--config`, `--verbose`); **LocalFlags** solo subcommand. `PreRun`, `PostRun` hooks para setup/teardown. `Args` validators: `cobra.ExactArgs(1)`, `MinimumNArgs`.

**Viper** integración: lee YAML/TOML/env; bind flags con `viper.BindPFlag`. Precedence flags > env > file. Útil CLIs DevOps y herramientas platform — mismo stack muchos proyectos cloud-native Go.

Completions: `cmd.RegisterFlagCompletionFunc` — UX profesional. Genera markdown docs con `doc.GenMarkdownTree`. Version subcommand estándar `--version`.

Testing: ejecuta command con args slice sin shell; capture output buffers. Estructura `cmd/` package separado de `internal/` lógica — main delgado.

Migración desde flag: un command por acción, flags locales claros, mensajes error accionables — CLIs son API para humanos y CI.

Cobra genera shell completion (bash/zsh/fish) — habilita en onboarding del equipo. Estructura `cmd/` por dominio (`cmd/api`, `cmd/worker`) compartiendo `internal/`. NestJS CLI genera módulos; Cobra + manual layout te da control total del árbol de comandos.

PersistentPreRun es ideal para cargar config y slog global antes de cada subcomando. Evita lógica pesada en init() — dificulta testing y arranque lento.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

NestJS no aplica — compara con oclif o commander Node. Cobra RunE ≈ async handler con error return. Viper ≈ dotenv + config module layered.

---

## Ejemplos

### Ejemplo 1: Root y subcmd

```go
var rootCmd = &cobra.Command{
    Use:   "tasks",
    Short: "Gestor de tareas",
}

var addCmd = &cobra.Command{
    Use:   "add [title]",
    Args:  cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error {
        return addTask(args[0])
    },
}

func init() {
    rootCmd.AddCommand(addCmd)
}
```

### Ejemplo 2: Persistent flag

```go
rootCmd.PersistentFlags().StringVar(&cfgFile, "config", "", "config file")
```

### Ejemplo 3: Execute

```go
func main() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}
```


---

## Buenas prácticas

1. RunE retorna error — no os.Exit en command
2. main delgado, lógica en internal/
3. Persistent flags para config global
4. Validators Args explícitos
5. Subcommand version y completion

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| os.Exit en Run | No testable | Return error |
| Flags duplicados entre cmds | Confusión | Persistent vs local |
| Viper implicit magic | Debug difícil | Documenta precedence |
| Init order init() | Side effects | Explicit wiring en main |

---

## Ejercicio guiado

1. Proyecto Cobra `tasks` con add, list, done.
2. Persistent --store path JSON file.
3. RunE + errors wrapped.
4. Test list vacío y add duplicado.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Añade shell completion bash/zsh y doc markdown auto-generada en docs/.

---

## Recursos

- https://github.com/spf13/cobra
- https://github.com/spf13/viper
- https://cobra.dev/

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] Command tree Cobra
- [ ] RunE testable

**Siguiente:** [Día 20 — Lab CLI Tareas](../dia-05/dia-05.md)
