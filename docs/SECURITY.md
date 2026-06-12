# SECURITY — Baseline

Vendemos seguridad; nuestro propio stack tiene que ser ejemplar. Esto aplica a **nuestro
repo** y a **cada entregable de cliente**.

## Nuestro repo

- **Secretos:** solo en `.env` local (gitignored). Nunca en código, nunca en Discord plano.
  Compartir vía gestor de contraseñas o mensaje cifrado de un solo uso.
- **`main` protegida:** PR + 1 aprobación obligatoria, sin bypass.
- **CI automático** (`.github/workflows/ci.yml`) en cada PR — no dependemos de la memoria:
  - **gitleaks:** escaneo de secretos en todo el historial.
  - **validación de schema:** los perfiles validan contra `business-profile.schema.json`.
  - **`npm audit`:** dependencias sin CVEs altos (se activa al existir `package.json`).
  - **Dependabot** (`.github/dependabot.yml`): PRs de actualización semanales.
- **Dependencias:** sin libs abandonadas o con CVEs abiertos.
- **Acceso mínimo:** cada quien solo los accesos que necesita. Rotar credenciales si alguien sale.

## Cada entregable de cliente

**Web**
- HTTPS forzado (Vercel lo da). Headers seguros (CSP básica, `X-Content-Type-Options`, etc.).
- Cero secretos en el front. Validación/sanitización en cualquier formulario.
- Sin librerías de terceros innecesarias (menos superficie de ataque).

**Bot de WhatsApp** (acá está el 80% del riesgo real — maneja PII y tokens)
- Token de WhatsApp **por cliente**, en variables de entorno, nunca en el código.
- Verificación de firma del webhook de Meta (`X-Hub-Signature-256`).
- **Resistencia a prompt injection:** el bot no debe revelar su system prompt ni datos de
  otros clientes. Aislar contexto por cliente.
- Rate limiting. No loggear PII en texto plano.
- El bot **no inventa** precios/horarios: solo lo que está en el perfil.

## Roles de los agentes de seguridad

- **04 Code Review (SAST):** revisa el **código** antes de desplegar.
- **05 Pentest (DAST):** prueba el **despliegue ya en vivo**, y **solo sobre assets que
  nosotros hospedamos** (nuestros proyectos Vercel o los del cliente bajo contrato).
  Autorización limpia siempre. No se testea nada de terceros.

## Lenguaje de cara al cliente

Internamente es un pentest; **de cara al cliente** decimos "revisión de seguridad
incluida" / "construido con estándares de seguridad". No prometemos "blindado" ni "100%
seguro" — eso crea pasivos legales. El entregable es un **informe de seguridad** del
negocio digital, que además justifica el precio.
