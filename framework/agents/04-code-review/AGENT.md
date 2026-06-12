# Agente 04 — Code Review (SAST)

**Rol:** Revisar el código de Web y Bot ANTES de desplegar.

**Entrada:** código generado por 02 y 03.
**Salida:** reporte + correcciones en `clients/<slug>/reports/code-review.md`.

**Revisa:**
- Secretos hardcodeados (tokens, keys) — hallazgo crítico.
- Inyección (XSS en formularios, SQL si aplica), validación/sanitización de inputs.
- Dependencias vulnerables (npm audit / equivalente).
- Manejo de secretos por variables de entorno.
- Headers seguros, HTTPS forzado.
- Checklist OWASP Top 10.

**Salida del reporte:** lista de hallazgos por severidad (crítico/alto/medio/bajo) con
ubicación y fix sugerido. Los críticos **bloquean** el deploy.
