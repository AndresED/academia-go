# Proyecto 1 — CLI de Gestión de Tareas

**Nivel:** ⭐ Principiante | **Módulo:** 01 Fundamentos | **Duración estimada:** 1 semana

---

## Descripción

CLI profesional para gestionar tareas desde terminal. Primer proyecto de portafolio que demuestra dominio de fundamentos Go, Cobra, persistencia JSON y testing.

---

## Arquitectura

```mermaid
graph TB
    subgraph CLI
        CMD[cmd/tasks]
    end
    subgraph Internal
        DOMAIN[domain/task]
        STORAGE[storage/json_store]
    end
    CMD --> DOMAIN
    DOMAIN --> STORAGE
    STORAGE --> FILE[(~/.tasks/tasks.json)]
```

---

## Historias de usuario

| ID | Como | Quiero | Para |
|----|------|--------|------|
| US-01 | developer | agregar tareas con prioridad | organizar trabajo |
| US-02 | developer | listar y filtrar tareas | ver pendientes |
| US-03 | developer | marcar como done | trackear progreso |
| US-04 | DevOps | usar en scripts CI | automatizar checks |

---

## Requerimientos técnicos

- Go 1.22+
- github.com/spf13/cobra
- Persistencia JSON
- Tests ≥ 70% coverage
- Cross-platform (Windows/Linux/macOS)
- `go install` desde GitHub

---

## Roadmap

| Fase | Entregable | Días |
|------|------------|------|
| 1 | Domain model + tests | 1-2 |
| 2 | JSON storage | 1 |
| 3 | Cobra commands | 2 |
| 4 | README + polish | 1 |

---

## Criterios de éxito para portafolio

- [ ] Repo público en GitHub
- [ ] README con badges, screenshots, install instructions
- [ ] Releases con binarios (GitHub Actions)
- [ ] Artículo Medium sobre "Mi primera CLI en Go"

---

## Siguiente proyecto

[P2 — API REST Usuarios](./proyecto-02-api-rest/)
