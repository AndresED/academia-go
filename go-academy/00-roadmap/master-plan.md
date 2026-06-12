# Plan Maestro — Go Academy

## Visión

Transformar un Backend Engineer Senior (TypeScript/NestJS) en un **Go Senior** capaz de:

- Diseñar APIs y microservicios production-ready
- Implementar Clean Architecture y CQRS en Go
- Operar sistemas cloud-native en AWS/Kubernetes
- Pasar entrevistas Mid/Senior/Staff
- Construir un SaaS multi-tenant como proyecto capstone

---

## Calendario completo (17 semanas)

### Mes 1 — Fundamentos de Go (Semanas 1-4)

| Semana | Tema | Objetivo semanal | Proyecto |
|--------|------|------------------|----------|
| 1 | Entorno, sintaxis, tipos | Escribir programas Go compilables con tipos y control de flujo | — |
| 2 | Structs, métodos, interfaces | Modelar dominio con structs e interfaces implícitas | — |
| 3 | Errores, paquetes, testing | Manejar errores idiomáticamente y escribir tests | — |
| 4 | I/O, archivos, CLI | Construir CLI profesional con cobra | **Proyecto 1: CLI Tareas** |

**Objetivo mensual:** Dominar fundamentos de Go y publicar CLI funcional en GitHub.

---

### Mes 2 — Backend con Go (Semanas 5-7)

| Semana | Tema | Objetivo semanal | Proyecto |
|--------|------|------------------|----------|
| 5 | net/http, routing, middleware | Servir HTTP sin framework | — |
| 6 | Gin, JSON, validación | API REST con Gin y DTOs | — |
| 7 | PostgreSQL, JWT, CRUD | API autenticada con persistencia | **Proyecto 2: API Usuarios** |

**Objetivo mensual:** API REST production-ready con auth JWT y PostgreSQL.

---

### Mes 3 — Arquitectura y Concurrencia (Semanas 8-11)

| Semana | Tema | Objetivo semanal | Proyecto |
|--------|------|------------------|----------|
| 8 | Clean Architecture, ports/adapters | Separar dominio de infraestructura | — |
| 9 | Testing avanzado, observabilidad | 80%+ coverage, logs/metrics/traces | **Proyecto 3: CRUD Órdenes** |
| 10 | Goroutines, channels, select | Concurrencia segura básica | — |
| 11 | Context, worker pools, pipelines | Procesamiento concurrente robusto | **Proyecto 4: Worker Eventos** |

**Objetivo mensual:** Sistema de órdenes con arquitectura limpia + worker concurrente.

---

### Mes 4 — Microservicios y Cloud (Semanas 12-15)

| Semana | Tema | Objetivo semanal | Proyecto |
|--------|------|------------------|----------|
| 12 | gRPC, Protocol Buffers | Comunicación inter-servicio tipada | — |
| 13 | Eventos, sagas, outbox | Microservicios desacoplados | **Proyecto 5: Microservicio Pagos** |
| 14 | Docker, multi-stage, healthchecks | Contenedores optimizados | — |
| 15 | Kubernetes, AWS, CI/CD | Deploy automatizado en cloud | **Proyecto 6: Sistema Distribuido** |

**Objetivo mensual:** Microservicio de pagos desplegado en K8s con CI/CD.

---

### Mes 5 — Nivel Senior (Semanas 16-17)

| Semana | Tema | Objetivo semanal | Proyecto |
|--------|------|------------------|----------|
| 16 | Performance, profiling, GC | Optimizar hot paths con pprof | — |
| 17 | CQRS, multi-tenant, capstone | SaaS completo multi-tenant | **Proyecto 7-8: SaaS Senior** |

**Objetivo mensual:** SaaS multi-tenant deployable + certificación.

---

## Objetivos diarios — convención

Cada archivo `dia-XX.md` sigue esta estructura temporal:

```
Teoría ..................... 25-35 min
Comparación TS ............. 10 min (cuando aplique)
Ejemplos ................... 15-20 min
Ejercicio guiado ........... 15-20 min
Laboratorio ................ 30-45 min
Reto adicional ............. 15-20 min (opcional)
Checklist .................. 5 min
```

| Ritmo | Contenido mínimo | Contenido completo |
|-------|------------------|-------------------|
| 60 min | Teoría + Ejercicio guiado | — |
| 90 min | + Laboratorio (parcial) | — |
| 120 min | Día completo | + Reto adicional |

---

## Mapa de laboratorios empresariales

| # | Laboratorio | Módulo | Escenario |
|---|-------------|--------|-----------|
| L01 | CLI Gestión de Tareas | 01 | Startup productividad |
| L02 | Validador de Configuración | 01 | DevOps config-as-code |
| L03 | API REST Usuarios + JWT | 02 | SaaS auth service |
| L04 | CRUD Inventario PostgreSQL | 02 | E-commerce backend |
| L05 | Sistema de Órdenes (Clean Arch) | 03 | Marketplace B2B |
| L06 | Motor de Promociones | 03 | Retail pricing engine |
| L07 | Worker de Eventos | 04 | Event-driven pipeline |
| L08 | Rate Limiter Distribuido | 04 | API gateway protection |
| L09 | Microservicio Pagos gRPC | 05 | Fintech payment rail |
| L10 | Saga Orquestación Pedidos | 05 | E-commerce checkout |
| L11 | Deploy K8s Multi-Env | 06 | Platform engineering |
| L12 | Observabilidad Full Stack | 06 | SRE dashboard |
| L13 | SaaS Multi-Tenant | 07 | B2B platform capstone |

---

## Sistema de evaluación

Al final de cada módulo (01-07):

1. **Examen teórico** — 10 preguntas abiertas
2. **Examen práctico** — Laboratorio timed
3. **Solución esperada** — Código de referencia
4. **Rúbrica** — Excelente / Bueno / Regular / Deficiente

Ubicación: `XX-modulo/evaluacion/`

---

## Proyectos de portafolio (progresivos)

| # | Proyecto | Módulo sugerido | Complejidad |
|---|----------|-----------------|-------------|
| P1 | CLI Tareas | 01 | ⭐ |
| P2 | API REST Usuarios | 02 | ⭐⭐ |
| P3 | CRUD Órdenes Clean Arch | 03 | ⭐⭐⭐ |
| P4 | Microservicio Inventario | 05 | ⭐⭐⭐ |
| P5 | gRPC Servicio Pagos | 05 | ⭐⭐⭐⭐ |
| P6 | Sistema Distribuido Eventos | 06 | ⭐⭐⭐⭐ |
| P7 | SaaS Multi-Tenant | 07 | ⭐⭐⭐⭐⭐ |
| P8 | Proyecto Senior (libre) | 07 | ⭐⭐⭐⭐⭐ |

Detalle: [09-portfolio-projects/](../09-portfolio-projects/)

---

## Preparación entrevistas

Módulo paralelo desde semana 8:

- **Junior** — Sintaxis, tipos, errores básicos
- **Mid** — HTTP, concurrencia, testing
- **Senior** — Arquitectura, performance, diseño de sistemas
- **Staff** — Trade-offs, liderazgo técnico, escalabilidad

Ubicación: [08-interview-preparation/](../08-interview-preparation/)

---

## Generación de contenido (marca personal)

Por cada semana completada, genera en [10-content-creation/](../10-content-creation/):

- Publicación LinkedIn
- Artículo Medium
- Hilo Twitter/X
- Guion video corto (60-90s)
- Idea carrusel (5-7 slides)

---

## Certificación final

Requisitos en [12-certification/](../12-certification/):

- [ ] Completar 7 módulos con evaluación ≥ "Bueno"
- [ ] 6+ proyectos de portafolio en GitHub
- [ ] SaaS multi-tenant deployado
- [ ] Simulación entrevista Senior aprobada
- [ ] Artículo técnico publicado

---

## Próximo paso

👉 [Semana 01, Día 01 — Instalación y primer programa](../01-fundamentos/semana-01/dia-01/dia-01.md)
