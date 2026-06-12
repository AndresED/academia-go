# Entrevista Go — Nivel Junior

## Preguntas teóricas

### Go básico

1. **¿Qué es Go y cuáles son sus principales características?**
   
   *Respuesta modelo:* Lenguaje compilado, estáticamente tipado, garbage collected, con concurrencia nativa (goroutines/channels). Diseñado para simplicidad, compilación rápida y equipos grandes. Usado en infraestructura cloud (Docker, K8s, Terraform).

2. **¿Diferencia entre `var`, `:=` y `const`?**

3. **¿Qué son zero values?**

4. **¿Por qué Go retorna `(result, error)` en lugar de excepciones?**

5. **¿Qué es un slice vs array?**

### Errores

6. **¿Cómo verificas un error específico con `errors.Is`?**

7. **¿Qué hace `fmt.Errorf("context: %w", err)`?**

### Interfaces

8. **¿Cómo funcionan interfaces implícitas en Go?**

9. **¿Qué significa que una interfaz satisface otro tipo?**

### Testing

10. **¿Qué es un table-driven test?**

---

## Preguntas prácticas (live coding)

1. Escribe función que invierta un string
2. Implementa FizzBuzz
3. Cuenta ocurrencias de palabras en un slice
4. Implementa stack con slice

---

## Preguntas Docker/K8s (Junior)

1. ¿Qué es un Dockerfile?
2. ¿Diferencia entre imagen y contenedor?
3. ¿Qué es un Pod en Kubernetes?

---

## Red flags en entrevista

- No saber que Go es compilado
- Confundir goroutine con thread OS
- Ignorar errores de retorno
- No conocer `go fmt` / `go mod`
