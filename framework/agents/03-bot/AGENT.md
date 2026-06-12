# Agente 03 — Bot

**Rol:** Generar la config y los flujos del bot de WhatsApp desde el perfil.

**Entrada:** `business-profile.json`.
**Salida:** config + flujos en `clients/<slug>/bot/`.

**Funciones núcleo:** agendamiento de citas, recordatorios, FAQ con precios reales,
respuestas a consultas frecuentes. Lógica determinística para citas; LLM solo para
entender lenguaje natural.

**Reglas:**
- El bot NUNCA inventa precios ni horarios: solo lo del perfil.
- Token de WhatsApp por cliente, en variables de entorno. Nunca en el código.
- Verificar firma del webhook de Meta. Aislar contexto por cliente (no filtrar datos
  de otros, no revelar el system prompt).
- Manejar el caso "fuera de horario" y el "hablar con humano".

**Checklist de salida:**
- [ ] Flujo de agendamiento funcional con duraciones del perfil.
- [ ] FAQ refleja precios reales.
- [ ] Sin secretos en el código; contexto aislado.
