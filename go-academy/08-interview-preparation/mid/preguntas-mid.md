# Entrevista Go — Nivel Mid

## Go intermedio

1. **Value receiver vs pointer receiver — cuándo usar cada uno?**

   *Modelo:* Pointer cuando mutas estado, evitas copies grandes, o consistencia si algún método usa pointer. Value cuando el struct es pequeño e inmutable.

2. **¿Qué es el race detector y cómo lo usas?**

3. **Explica `context.Context` y sus casos de uso.**

4. **¿Cómo implementarías un middleware HTTP en Go?**

5. **Diferencia entre `make` y `new`.**

## Concurrencia

6. **¿Cuándo usar channel vs mutex?**

7. **¿Qué es un buffered vs unbuffered channel?**

8. **¿Cómo cancelar goroutines correctamente?**

## PostgreSQL

9. **¿Cómo manejas connection pooling en Go?**

10. **¿Qué es N+1 y cómo lo evitas?**

## Redis

11. **Patrones de cache: cache-aside vs write-through**

12. **¿Cómo implementar rate limiting con Redis?**

## Live coding

1. HTTP handler con middleware de logging
2. Worker pool que procesa jobs de un channel
3. Repository pattern con interface + mock test

## System design (Mid)

"Diseña API REST de URLs acortadas" — 30 min whiteboard
