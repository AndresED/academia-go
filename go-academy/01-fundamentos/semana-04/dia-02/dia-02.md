# Día 17 — JSON

**Módulo:** 01 Fundamentos | **Semana:** 4 | **Día:** 2

| Ritmo | Tiempo estimado |
|-------|-----------------|
| 60 min | Teoría + Ejercicio guiado |
| 90 min | + Laboratorio parcial |
| 120 min | Día completo + Reto |

---

## Objetivo

Al finalizar este día podrás:

- Serializar y deserializar con encoding/json
- Configurar struct tags omitempty, string, -
- Usar json.Decoder/Encoder para APIs streaming
- Manejar json.RawMessage y tipos dinámicos con cuidado

---

## Teoría

**json.Marshal/Unmarshal** mapean structs ↔ JSON via reflection y tags. Campos no exportados ignorados. `omitempty` omite zero values — distinto de `null` explícito con punteros. Backend DTOs duplican shape de dominio con tags — no expongas entidades internas directamente.

**json.Decoder** en HTTP body: `json.NewDecoder(r.Body).Decode(&dto)` — streaming, un objeto; para arrays considera token loop o Decode repetido. **DisallowUnknownFields** en Decoder strict mode — rechaza campos extra, útil en APIs versionadas.

Números JSON a `interface{}` unmarshaling → `float64` — cuidado IDs grandes; usa json.Number o unmarshaling a struct tipado. **RawMessage** retiene JSON crudo para parse diferido — webhooks con payloads heterogéneos.

Custom types: implementa `MarshalJSON`/`UnmarshalJSON` para Money, Date sin timezone bugs. **time.Time** RFC3339 por defecto — alinea con OpenAPI.

Performance: jsoniter/sonic opcionales en hot paths — stdlib suficiente mayoría APIs. Reutiliza buffers con json.Encoder en responses HTTP.

Seguridad: limita tamaño body con `http.MaxBytesReader` antes de Decode — evita DoS JSON gigante. Sanitiza antes de loguear payloads.

Versiona contratos JSON con campos nuevos opcionales y `omitempty` para compatibilidad hacia atrás. Para APIs públicas, documenta breaking changes y usa content negotiation solo si el equipo lo domina. NestJS `class-transformer` ↔ tags json; valida con tests round-trip marshal/unmarshal en CI.

Evita `map[string]interface{}` en hot paths — pierdes type safety y alloc extra. Prefer structs o `json.RawMessage` diferido cuando el schema es parcialmente dinámico.

En producción, documenta decisiones de diseño en ADRs y alinea el equipo backend con contratos OpenAPI o proto. Mide latencia p50/p99 y error rate desde el primer deploy; sin métricas no puedes validar que el patrón escala. Compara siempre con el equivalente NestJS que ya conoces para acelerar adopción del equipo y reducir sorpresas en code review.

Los tests deben cubrir happy path, errores de validación y timeouts. Usa table-driven tests y httptest o grpc test server según capa. CI con `-race` en paquetes concurrentes evita sorpresas en staging y es especialmente importante cuando el día introduce I/O concurrente o estado compartido entre goroutines.

---

## Comparación con TypeScript

class-transformer + JSON.stringify ≈ Marshal con tags. zod parse ≈ Decode + validación manual. unknown JSON → interface{} peligroso como any. NestJS @Body() dto → struct + validator.

---

## Ejemplos

### Ejemplo 1: Marshal Unmarshal

```go
type UserDTO struct {
    ID    int64  `json:"id"`
    Email string `json:"email"`
}

func main() {
    u := UserDTO{ID: 1, Email: "a@b.com"}
    b, _ := json.Marshal(u)
    var out UserDTO
    _ = json.Unmarshal(b, &out)
}
```

### Ejemplo 2: Decoder strict

```go
dec := json.NewDecoder(r)
dec.DisallowUnknownFields()
if err := dec.Decode(&req); err != nil {
    http.Error(w, err.Error(), 400)
}
```

### Ejemplo 3: RawMessage

```go
type Envelope struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"`
}
```


---

## Buenas prácticas

1. DTOs separados con tags explícitos
2. Limita tamaño JSON en handlers
3. DisallowUnknownFields en APIs públicas
4. Punteros para optional/nullable fields
5. RFC3339 para timestamps en APIs

---

## Errores comunes

| Error | Causa | Solución |
|-------|-------|----------|
| Unmarshal a interface{} | float64 para ints | Struct tipado |
| omitempty vs null confusión | Clientes TS distintos | Documenta contrato |
| Tags mal escritos | Campos silenciosos | Tests round-trip JSON |
| Marshal entidad con secretos | Leak en API | DTO dedicado |

---

## Ejercicio guiado

1. API memoria POST/GET users JSON.
2. DTO vs domain struct separados.
3. Test round-trip y unknown field rejection.
4. Pretty print en CLI debug flag.

---

## Laboratorio

Consolida los conceptos del día en un mini-programa en tu repo de aprendizaje.
Incluye README con objetivo, cómo ejecutar y qué demuestra cada archivo.


---

## Reto adicional

Implementa custom UnmarshalJSON para tipo Money (centavos int64, JSON string decimal).

---

## Recursos

- https://go.dev/blog/json
- https://pkg.go.dev/encoding/json
- https://go.dev/doc/effective_go#json

---

## Checklist

- [ ] Leí y entendí la teoría
- [ ] Completé ejercicio guiado
- [ ] Ejecuté `go fmt` y `go vet` sin issues
- [ ] Actualicé progress-tracker.md
- [ ] DTO vs domain JSON
- [ ] Decoder strict

**Siguiente:** [Día 18 — CLI flags](../dia-03/dia-03.md)
