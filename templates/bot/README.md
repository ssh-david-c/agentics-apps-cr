# Plantilla base — Bot de WhatsApp

Config y flujos base que el Agente 03 personaliza por cliente.

**Flujos estándar:** bienvenida, agendamiento, recordatorio, FAQ (precios reales),
fuera de horario, derivar a humano.

**Stack default:** Node + TypeScript, WhatsApp Cloud API, serverless en Vercel.

**Reglas:** token por cliente en env, verificación de firma del webhook, contexto
aislado por cliente, sin inventar datos.

> TODO Fase 2: construir el esqueleto real del bot acá.
