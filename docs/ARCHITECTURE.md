# ARQUITECTURA

## Principio rector

El **`business-profile.json`** (esquema en `schemas/business-profile.schema.json`) es la
**única fuente de verdad**. Todos los agentes leen de ahí. Si el intake es bueno, todo lo
demás sale solo. Ningún agente inventa datos: lo que no está en el perfil, se marca `TODO`.

## Pipeline

```
                         ┌─────────────────────────┐
   Formulario / URL ───► │  01 INTAKE              │
                         │  normaliza → perfil      │
                         └───────────┬─────────────┘
                                     │  business-profile.json
                     ┌───────────────┴───────────────┐
                     ▼                               ▼
              ┌────────────┐                  ┌────────────┐
              │  02 WEB    │                  │  03 BOT    │
              │  landing   │                  │  WhatsApp  │
              └─────┬──────┘                  └─────┬──────┘
                    └──────────────┬───────────────┘
                                   ▼
                          ┌──────────────────┐
                          │ 04 CODE REVIEW   │  (SAST, antes de desplegar)
                          └────────┬─────────┘
                                   ▼
                           deploy a Vercel (assets propios)
                                   ▼
                          ┌──────────────────┐
                          │ 05 PENTEST       │  (DAST, sobre lo desplegado)
                          └────────┬─────────┘
                                   ▼
                          ┌──────────────────┐
                          │ 06 QA (gate)     │  aprueba o devuelve
                          └────────┬─────────┘
                                   ▼
                               ENTREGA
```

## Carpetas

| Carpeta                 | Qué vive ahí                                                |
|-------------------------|------------------------------------------------------------|
| `framework/orchestrator`| Coordinación del pipeline (Fase 2+). En Fase 1 es manual.   |
| `framework/agents/<n>`  | `AGENT.md` con rol, entrada, salida y checklist de cada uno.|
| `schemas/`              | Esquema JSON del perfil de negocio.                         |
| `templates/web`         | Plantilla base de la landing (HTML + Tailwind).            |
| `templates/bot`         | Plantilla base del bot (flujos, FAQ, recordatorios).       |
| `clients/<slug>`        | Perfil + entregables por cliente. PII = gitignored.        |

## Fase 1 vs Fase 3 (cómo "corren" los agentes)

- **Fase 1 (hoy):** cada `AGENT.md` se usa como **prompt** a mano con Claude/Claude Code.
- **Fase 3 (futuro):** cada agente = llamada a la **Claude API** desde el orquestador,
  desplegado como servicio. El `AGENT.md` no cambia; cambia quién lo ejecuta.

Esto mantiene los agentes **portables**: el mismo spec sirve manual, en Claude Code o vía API.

## Sub-agentes

Los agentes pueden tener sub-agentes cuando un paso es complejo (ej. el Bot puede tener
un sub-agente para "flujo de agendamiento" y otro para "FAQ de precios"). Regla: **no
sobre-ingeniería** — solo se parte en sub-agentes si reduce errores o tokens de verdad.
