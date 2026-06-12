# Estructura Mejorada — Go Academy

Propuesta de estructura superior a la original, optimizada para backend engineers con background NestJS/TS.

## Mejoras vs estructura original

| Original | Mejorado | Razón |
|----------|----------|-------|
| 10 módulos lineales | 7 módulos + 5 transversales | Menos fragmentación |
| Sin módulo concurrencia dedicado | `04-concurrency` separado | Crítico para Go Senior |
| Portfolio al final | `09-portfolio-projects` paralelo desde S4 | Aprendizaje aplicado |
| Evaluaciones implícitas | `11-evaluations` + rúbricas | Feedback medible |
| Sin generación contenido | `10-content-creation` | Marca personal integrada |
| Sin certificación | `12-certification` | Meta clara |

## Árbol completo

```
go-academy/
├── README.md
├── 00-roadmap/
│   ├── master-plan.md
│   └── estructura-mejorada.md
├── 01-fundamentos/          # Semanas 1-4
│   ├── semana-01..04/
│   │   └── dia-01..05/dia-XX.md
│   ├── labs/
│   └── evaluacion/
├── 02-backend/              # Semanas 5-7
├── 03-clean-architecture/   # Semanas 8-9
├── 04-concurrency/          # Semanas 10-11
├── 05-microservices/        # Semanas 12-13
├── 06-cloud-native/         # Semanas 14-15
├── 07-senior-level/         # Semanas 16-17
├── 08-interview-preparation/
│   ├── junior/
│   ├── mid/
│   ├── senior/
│   └── staff/
├── 09-portfolio-projects/
│   └── proyecto-01..08/
├── 10-content-creation/
│   └── semanas/
├── 11-evaluations/
├── 12-certification/
└── templates/
    ├── feedback-template.md
    ├── progress-tracker.md
    ├── mentor-mode.md
    └── dia-template.md
```

## Convenciones de archivos

- **Día:** `dia-XX/dia-XX.md` — contenido completo del día
- **Lab:** embebido en día 5 de semana o `labs/lab-XX.md`
- **Evaluación:** `evaluacion/evaluacion-modulo-XX.md`
- **Contenido:** `10-content-creation/semanas/semana-XX.md` (generado por estudiante)

## Flujo de aprendizaje

```mermaid
graph TD
    A[Día N teoría] --> B[Ejercicio guiado]
    B --> C[Laboratorio]
    C --> D{Feedback mentor}
    D -->|Aprobado| E[Día N+1]
    D -->|Revisión| C
    E --> F{Fin semana?}
    F -->|Sí| G[Contenido LinkedIn/Medium]
    F -->|No| A
    G --> H{Fin módulo?}
    H -->|Sí| I[Evaluación módulo]
    H -->|No| A
    I --> J{Fin programa?}
    J -->|Sí| K[Certificación]
```

## Integración con ruta.md existente

Tu `ruta.md` original se mapea así:

| Fase ruta.md | Go Academy |
|--------------|------------|
| Fase 1 Fundamentos | 01-fundamentos |
| Fase 2 Backend | 02-backend |
| Fase 3 Arquitectura | 03-clean-architecture |
| Fase 4 Cloud/Micro | 04 + 05 + 06 |
| Fase 5 Senior | 07-senior-level |

La academia expande cada fase en semanas/días con laboratorios y evaluaciones.
