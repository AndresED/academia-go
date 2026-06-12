# Go Academy — Bootcamp Profesional para Backend Engineers

Academia autodidacta diseñada para desarrolladores Backend Senior con experiencia en **TypeScript, NestJS, Docker, Kubernetes, AWS, Arquitectura Hexagonal, CQRS y Microservicios** que desean alcanzar nivel **Senior profesional en Go**.

## Perfil objetivo

- Experiencia backend profesional (no se asume conocimiento previo de Go)
- Familiaridad con APIs REST, bases de datos, contenedores y cloud
- Objetivo: diseñar, desarrollar y desplegar sistemas productivos en Go

## Duración del programa

| Ritmo | Horas/día | Duración total | Semanas |
|-------|-----------|----------------|---------|
| Intensivo | 120 min | ~17 semanas | 85 días hábiles |
| Estándar | 90 min | ~22 semanas | 85 días hábiles |
| Relajado | 60 min | ~34 semanas | 85 días hábiles |

**Total:** 17 semanas × 5 días = **85 días de estudio**

## Estructura de módulos

| # | Módulo | Semanas | Objetivo |
|---|--------|---------|----------|
| 00 | [Roadmap](./00-roadmap/) | — | Plan maestro y navegación |
| 01 | [Fundamentos](./01-fundamentos/) | 1-4 | Go desde cero hasta CLI profesional |
| 02 | [Backend](./02-backend/) | 5-7 | HTTP, Gin, PostgreSQL, JWT |
| 03 | [Clean Architecture](./03-clean-architecture/) | 8-9 | Hexagonal, testing, observabilidad |
| 04 | [Concurrencia](./04-concurrency/) | 10-11 | Goroutines, channels, context |
| 05 | [Microservicios](./05-microservices/) | 12-13 | gRPC, service mesh, eventos |
| 06 | [Cloud Native](./06-cloud-native/) | 14-15 | Docker, K8s, AWS, CI/CD |
| 07 | [Senior Level](./07-senior-level/) | 16-17 | Performance, CQRS, SaaS |
| 08 | [Entrevistas](./08-interview-preparation/) | — | Prep Junior → Staff |
| 09 | [Portafolio](./09-portfolio-projects/) | — | 8 proyectos progresivos |
| 10 | [Contenido](./10-content-creation/) | — | LinkedIn, Medium, X, video |
| 11 | [Evaluaciones](./11-evaluations/) | — | Exámenes y rúbricas |
| 12 | [Certificación](./12-certification/) | — | Proyecto final y criterios |

## Cómo usar esta academia

1. Lee el [Plan Maestro](./00-roadmap/master-plan.md)
2. Abre [progress-tracker.md](./templates/progress-tracker.md) y marca tu avance
3. Sigue el orden secuencial: `01-fundamentos/semana-01/dia-01/dia-01.md`
4. Completa laboratorios y usa [feedback-template.md](./templates/feedback-template.md)
5. Al terminar cada módulo, realiza la evaluación en `XX-modulo/evaluacion/`
6. Construye los proyectos de portafolio en paralelo desde el módulo 02

## Modo Mentor

Cuando completes un laboratorio, envía:

```
Completé el laboratorio [nombre]
```

Adjunta tu solución usando la plantilla de feedback. Actuaré como Tech Lead revisando arquitectura, calidad, rendimiento y anti-patrones.

Ver: [mentor-mode.md](./templates/mentor-mode.md)

## Convenciones de tiempo

Cada día incluye estimaciones para tres ritmos:

- **60 min** — Solo teoría + ejercicio guiado
- **90 min** — Teoría + ejercicio + laboratorio parcial
- **120 min** — Día completo incluyendo reto adicional

## Comparación con tu stack actual

| Concepto NestJS/TS | Equivalente Go | Módulo |
|-------------------|----------------|--------|
| `package.json` + npm | `go.mod` + go get | 01 |
| Interfaces explícitas | Interfaces implícitas (duck typing) | 01 |
| try/catch | Valores de error explícitos | 01 |
| Express/Nest controllers | net/http, Gin handlers | 02 |
| TypeORM/Prisma | sqlx, GORM, pgx | 02 |
| Nest modules + DI | Wire, manual DI, fx | 03 |
| RxJS Observables | Channels + goroutines | 04 |
| Nest microservices | gRPC + NATS/Kafka | 05 |
| Helm/K8s manifests | Igual, runtime Go optimizado | 06 |

---

**Empieza aquí:** [00-roadmap/master-plan.md](./00-roadmap/master-plan.md)
