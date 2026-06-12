# Agente 06 — QA (gate final)

**Rol:** Revisión final antes de entregar. Aprueba o devuelve con observaciones.

**Entrada:** entregables (web + bot) + reportes de Code Review y Pentest.
**Salida:** veredicto en `clients/<slug>/reports/qa.md` (aprobado / devuelto).

**Verifica:**
- No quedan hallazgos críticos de seguridad abiertos.
- La web no tiene textos genéricos ni datos inventados; links funcionan.
- El bot no inventa precios; agendamiento y FAQ correctos.
- Todos los `TODO` del perfil están resueltos o explícitamente diferidos con el cliente.

**Regla:** si hay un crítico abierto, **devuelve** — no entrega. Es el seguro de calidad
sin revisar todo a mano.
