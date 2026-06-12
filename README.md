# Agencia Framework

Fábrica interna para producir **web + bot de WhatsApp** (y luego publicaciones) para
micronegocios de servicios, con **seguridad revisada** como diferenciador.

> 📌 La fuente de verdad del proyecto es **[`CLAUDE.md`](./CLAUDE.md)**. Empezá por ahí.

---

## Quickstart (las dos personas, una sola vez)

```bash
# 1. Clonar
git clone <url-del-repo> && cd agencia-framework

# 2. Secretos locales (NO se commitea)
cp .env.example .env
# rellenar .env con las credenciales reales (pasadas por canal seguro)

# 3. Abrir con Claude Code (lee CLAUDE.md automáticamente)
#    y empezar por el dogfood: nuestro propio cliente de prueba.
```

## Estructura

```
.
├── CLAUDE.md                 # contexto maestro (LEER PRIMERO)
├── README.md
├── .env.example              # plantilla de secretos
├── .gitignore
├── docs/
│   ├── SETUP.md              # setup del ambiente a dos personas + workflow
│   ├── ARCHITECTURE.md       # agentes, flujo y carpetas en detalle
│   ├── SECURITY.md           # baseline de seguridad (predicamos con el ejemplo)
│   └── POSITIONING.md        # mensaje, propuesta de valor, contra qué competimos
├── framework/
│   ├── orchestrator/         # coordina el pipeline (Fase 2+)
│   └── agents/               # spec de cada agente (01..06)
├── schemas/
│   └── business-profile.schema.json   # JSON de intake = fuente de verdad
├── templates/
│   ├── web/                  # plantilla base de landing (HTML + Tailwind)
│   └── bot/                  # plantilla base del bot de WhatsApp
└── clients/
    └── _example/             # perfil de ejemplo (El Patrón)
```

## Flujo de producción (resumen)

`Intake → Web + Bot → Code Review → deploy → Pentest → QA → entrega`

## Estado

**Fase 1: semi-manual + dogfooding.** Construimos primero nuestra propia agencia con el
framework, validamos y refinamos. Ver `CLAUDE.md` §2.
