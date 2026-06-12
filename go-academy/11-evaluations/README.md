# Evaluaciones — Índice

Plantilla reutilizable para módulos 02-07. Copia y adapta por módulo.

## Estructura estándar

Cada `evaluacion-modulo-XX.md` contiene:

1. **Examen teórico** — 10 preguntas abiertas
2. **Examen práctico** — Laboratorio del módulo
3. **Solución esperada** — Estructura de referencia
4. **Rúbrica** — Excelente / Bueno / Regular / Deficiente

## Evaluaciones por módulo

| Módulo | Archivo | Lab asociado |
|--------|---------|--------------|
| 01 | [../01-fundamentos/evaluacion/](../01-fundamentos/evaluacion/evaluacion-modulo-01.md) | L01 CLI Tareas |
| 02 | evaluacion-modulo-02.md | L03 API Usuarios |
| 03 | evaluacion-modulo-03.md | L05 Sistema Órdenes |
| 04 | evaluacion-modulo-04.md | L07 Worker Eventos |
| 05 | evaluacion-modulo-05.md | L09 Pagos gRPC |
| 06 | evaluacion-modulo-06.md | L11 Deploy K8s |
| 07 | evaluacion-modulo-07.md | L13 SaaS Multi-Tenant |

## Plantilla rúbrica (copiar)

| Criterio | Excelente (9-10) | Bueno (7-8) | Regular (5-6) | Deficiente (1-4) |
|----------|------------------|-------------|-----------------|------------------|
| Funcionalidad | Supera requisitos | Cumple todos | Parcial | No funciona |
| Arquitectura | Production-ready | Separación clara | Acoplamiento | Sin estructura |
| Errores | Wrapping + tipos | Correcto básico | Algunos ignorados | Panics |
| Testing | ≥80% + edge cases | ≥70% | Mínimo | Sin tests |
| Idiomático Go | Effective Go | Convenciones OK | Estilo TS | Anti-patrones |
| DevOps/Deploy | CI/CD + cloud | Docker funcional | Solo local | No deployable |

**Aprobación:** Promedio ≥ 7 en todos los criterios.
