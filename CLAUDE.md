# CLAUDE.md — Contexto maestro del proyecto

> Este archivo es la **fuente de verdad** del proyecto. Lo leen Claude Code y las
> dos personas del equipo. Si algo cambia (decisión, stack, agente), se actualiza
> acá **en el mismo PR** que el cambio. Nada de "memoria" suelta en chats.

---

## 1. Qué es esto

Somos una **agencia done-for-you** para micronegocios de servicios (barberías,
talleres, consultorios, etc.). Construimos **por el cliente** su presencia digital:
una **web** + un **bot de WhatsApp**. Más adelante, un set de **publicaciones**.

**El framework es nuestro.** Es nuestra fábrica interna: un pipeline de agentes que
produce cada entregable rápido, barato y con seguridad revisada. El cliente no compra
"agentes"; compra "no perder clientes" y "atención 24/7".

**Diferenciador central: seguridad (cybersec).** Ninguna agencia de este segmento
revisa seguridad. Nosotros sí, y es parte del pitch y del precio.

---

## 2. Fase actual

**Fase 1 — Semi-manual + dogfooding.**
- Corremos el pipeline a mano (con Claude / Claude Code) usando los prompts de cada agente.
- **Primer cliente de prueba = nosotros mismos**: construimos la web + bot de la agencia
  con el propio framework. Doble premio: validamos el flujo y nos queda el portafolio/demo.
- Objetivo de la fase: que los prompts produzcan buen output y detectar qué falta en el intake.

Fases siguientes (no construir todavía):
- **Fase 2** — Codificar el framework en este repo (módulos reales, orquestador).
- **Fase 3** — Desplegar como servicio (agentes vía API en backend). Solo si el volumen lo pide.

Principio: **no sobre-construir antes de validar.** Primero que funcione a mano.

---

## 3. Arquitectura del framework

**Patrón:** 1 orquestador + 6 agentes. El **JSON de perfil de negocio** (ver
`schemas/business-profile.schema.json`) es la **única fuente de verdad** que alimenta a todos.

```
Formulario / URL
      │
      ▼
[01 Intake] ──► business-profile.json  (fuente de verdad)
      │
      ├──────────────► [02 Web]  ─┐
      │                            ├─► [04 Code Review] ─► deploy (Vercel) ─► [05 Pentest] ─► [06 QA] ─► ENTREGA
      └──────────────► [03 Bot]  ─┘
```

| # | Agente       | Entrada            | Salida                                    |
|---|--------------|--------------------|-------------------------------------------|
| 01| Intake       | formulario / URL   | `business-profile.json` validado          |
| 02| Web          | perfil             | landing estática (HTML + Tailwind)         |
| 03| Bot          | perfil             | config + flujos del bot de WhatsApp        |
| 04| Code Review  | código de 02 y 03  | reporte SAST + correcciones                |
| 05| Pentest      | despliegue propio  | reporte DAST (sobre assets que hospedamos) |
| 06| QA           | todo + reportes    | gate final / aprobación de entrega         |

Cada agente tiene su spec en `framework/agents/<n>/AGENT.md`.

---

## 4. Decisiones de stack (confirmadas)

- **Hosting:** Vercel (web estática casi $0; bot como serverless functions).
- **Web (template base):** HTML + Tailwind **estático**. Para landings de barbería/taller,
  estático gana en velocidad, costo y superficie de ataque mínima. Variantes por rubro.
- **Bot / tooling del framework:** **Node + TypeScript** (confirmado). Un solo lenguaje,
  encaja con Vercel y con WhatsApp Cloud API.
- **WhatsApp:** Cloud API oficial de Meta. Un set de credenciales **por cliente**, nunca global.
- **Por cliente puede variar** lo que el caso pida; el **default del framework** es lo de arriba.

---

## 5. Convenciones del repo

- **Mono-repo.** Estructura en `docs/ARCHITECTURE.md`.
- **Ramas:** `main` protegida (sin push directo). Todo entra por **Pull Request**.
- **Review:** el PR lo revisa la otra persona **+** el Agente Code Review. Doble malla.
- **Issues + Projects** de GitHub para tareas. No metemos otra herramienta.
- **Discord** para comunicación. Webhook de GitHub → canal `#dev` (commits/PRs automáticos).
- **Commits:** mensajes claros en imperativo ("agrega schema de intake", no "cambios").

---

## 6. Seguridad (predicamos con el ejemplo)

Vendemos cybersec → nuestro propio repo es impecable. Ver `docs/SECURITY.md`.

- **Cero secretos en el código.** `.env` local + `.env.example` versionado.
- Los secretos reales se pasan **por canal seguro**, **nunca por Discord en texto plano**.
- Datos reales de clientes (PII) viven en `clients/<slug>/` y están **gitignored**;
  solo `clients/_example/` (datos ficticios) se versiona. Ver `.gitignore`.
- `main` con branch protection. Dependencias auditadas antes de cada deploy
  (CI: gitleaks + audit + validación de schema, ver `.github/workflows/ci.yml`).
- El **Pentest (agente 05) corre solo sobre assets que nosotros hospedamos** —
  autorización limpia, son nuestros despliegues o los del cliente bajo contrato.

---

## 7. Posicionamiento (para remar parejo)

Ver `docs/POSITIONING.md`. Resumen:

- **Vendemos el resultado, no la tech.** ("Atención 24/7", "no perdés clientes"), no "agentes y subagentes".
- **Cuña angosta:** done-for-you + cybersec + mercado local (CR) + un rubro a la vez.
- **No competimos a feature** con plataformas SaaS grandes (CRM, dashboards, integraciones).
  Competimos en servicio, seguridad y cercanía local.
- Onboarding tipo "dame tu link y te armo la demo" (eso es el Agente Intake desde URL).

---

## 8. Cómo trabajar en este repo (para Claude Code)

- Antes de generar cualquier entregable, leé el **perfil de negocio** del cliente en `clients/<slug>/`.
- Respetá los specs de cada agente en `framework/agents/`.
- Nunca inventes precios, horarios ni datos: si no están en el perfil, marcá `TODO` y avisá.
- Nunca escribas secretos en el código ni en los entregables.
- Salida de cada agente = lo que diga su `AGENT.md`, ni más ni menos.
- Si una decisión nueva se toma, actualizá este `CLAUDE.md` en el mismo PR.
