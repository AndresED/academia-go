# Día 28 — Validación

**Módulo:** 02 Backend | **Semana:** 6 | **Día:** 3

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Aplicar go-playground/validator via Gin binding tags
- Implementar validación custom y cross-field rules
- Retornar errores de validación estructurados al cliente
- Equivaler ValidationPipe y class-validator de NestJS

---

## Teoría

Gin integra **go-playground/validator/v10** via struct tags `binding:"required,email,min=8"`. Tags comunes: `required`, `email`, `uuid`, `oneof=active inactive`, `gte`, `lte`, `dive` para slices. Equivalente directo de `@IsEmail()`, `@MinLength(8)` en class-validator.

**ShouldBindJSON** retorna error agregado — parsea con `errors.As` a `validator.ValidationErrors` para respuesta campo a campo. Formato API amigable: `{ "errors": [{ "field": "email", "tag": "email" }] }` — clients frontend pueden mapear a form errors.

**Validación custom**: registra `binding.Validator.Engine().(*validator.Validate).RegisterValidation("slug", slugFunc)`. Para reglas cross-field (password confirm), usa struct level validation `RegisterStructValidation`. Domain validation (email único en DB) va en service layer, no en tags — tags solo formato/shape.

Validación URI/query: `ShouldBindQuery` con tags `form:"page" binding:"gte=1"`. URI params: struct con `uri:"id" binding:"uuid"`. Multipart: `ShouldBind` detecta content-type. Siempre valida antes de tocar DB.

Sanitización: trim strings en service o custom validator — `strings.TrimSpace`. No confíes en validación client-side. Rechaza unknown JSON fields con decoder strict si fuera de Gin binding path.

Testing: table-driven tests de validator sin HTTP — `validate.Struct(dto)` directo. Tests HTTP con payloads inválidos assert 400 + error schema.

`go-playground/validator/v10` registra validaciones custom (`validate:"tenant_slug"`). Devuelve errores de validación como 422 con lista de campos — UX API consistente.

Valida en borde HTTP y re-valida invariantes en dominio — defensa en profundidad. Nunca confíes solo en validación cliente.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

Nest ValidationPipe whitelist/forbidNonWhitelisted ≈ binding + DisallowUnknownFields manual. `@ValidateNested()` ≈ `dive` tag. Custom `@ValidatorConstraint` ≈ RegisterValidation. Exception BadRequestException ≈ c.JSON(400, errors).

---

## Ejemplos

### Ejemplo 1: Binding tags

```go
type SignupRequest struct {
    Email           string `json:"email" binding:"required,email"`
    Password        string `json:"password" binding:"required,min=8"`
    PasswordConfirm string `json:"password_confirm" binding:"required,eqfield=Password"`
}
```

### Ejemplo 2: Validation errors handler

```go
func handleBindError(c *gin.Context, err error) {
    var ve validator.ValidationErrors
    if errors.As(err, &ve) {
        out := make([]fieldError, 0, len(ve))
        for _, fe := range ve {
            out = append(out, fieldError{
                Field: fe.Field(),
                Tag:   fe.Tag(),
            })
        }
        c.JSON(http.StatusBadRequest, gin.H{"errors": out})
        return
    }
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
}
```

### Ejemplo 3: Custom validator

```go
func registerValidators(v *validator.Validate) error {
    return v.RegisterValidation("slug", func(fl validator.FieldLevel) bool {
        s := fl.Field().String()
        matched, _ := regexp.MatchString(`^[a-z0-9-]+$`, s)
        return matched
    })
}
```


---

## Buenas prácticas

1. Tags binding en DTOs transport layer
2. Errores validación estructurados 400
3. Reglas DB (unique) en service no en tags
4. Tests unitarios validator sin HTTP
5. Trim/sanitize strings antes persistir

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Solo err.Error() al cliente | UX pobre | Parse ValidationErrors |
| Validación unique email en tag | Imposible sin DB | Check en service |
| eqfield typo | Confirm password roto | Test cross-field |
| Olvidar binding required | Zero values pasan | Tags explícitos |

---

## Ejercicio guiado

1. SignupRequest con email, password, confirm.
2. handleBindError con field list JSON.
3. Custom slug validator en product DTO.
4. Table tests validator + HTTP 400 cases.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Integra validación i18n traduciendo tags a mensajes ES en middleware.

---

## Recursos

- https://github.com/go-playground/validator
- https://gin-gonic.com/docs/examples/binding-and-validation/
- https://pkg.go.dev/github.com/go-playground/validator/v10

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] ValidationErrors parseados
- [ ] Custom validators registrados

**Siguiente:** [Día 29 — Errores HTTP](../dia-04/dia-04.md)
