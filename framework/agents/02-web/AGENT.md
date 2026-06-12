# Agente 02 — Web

**Rol:** Generar la landing del cliente desde el perfil. Una sola página, responsive.

**Entrada:** `business-profile.json`.
**Salida:** sitio estático (HTML + Tailwind) en `clients/<slug>/web/`.

**Debe incluir:** nombre + tagline, servicios con precios, horarios, ubicación/mapa,
botón directo de WhatsApp, fotos reales (si no hay → placeholder + TODO, nunca genéricas
que aparenten ser del local).

**Reglas:**
- Usar la plantilla base de `templates/web` + variante por `vertical`.
- Aplicar `brand.tone` y `brand.primary_color`.
- Cero secretos en el front. HTTPS forzado (Vercel). Headers seguros.
- Textos específicos del negocio, no relleno genérico.

**Checklist de salida:**
- [ ] Responsive y rápida (estática).
- [ ] Botón de WhatsApp con el número del perfil.
- [ ] Sin datos inventados; TODOs visibles para el equipo, no para el cliente final.
