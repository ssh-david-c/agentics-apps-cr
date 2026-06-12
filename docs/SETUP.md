# SETUP — Ambiente a dos personas

Guía para dejar el ambiente listo y trabajar coordinados. Hacer **en orden**.

---

## A. Cuentas y accesos (una vez)

1. **GitHub**
   - Crear la organización o repo compartido (privado).
   - Invitar a la segunda persona como colaborador con permiso de escritura.
   - Activar **branch protection** en `main`:
     - Require pull request before merging ✅
     - Require 1 approval ✅
     - Do not allow bypassing ✅
2. **Vercel**
   - Crear cuenta/equipo. Conectar el repo de GitHub.
   - Cada deploy de cliente = proyecto Vercel separado (aislamiento).
3. **Discord**
   - Servidor con canales: `#general`, `#dev`, `#clientes`, `#seguridad`.
   - **Webhook GitHub → `#dev`**: GitHub repo → Settings → Webhooks, o la app de GitHub
     para Discord, para que commits y PRs caigan solos.
4. **Meta / WhatsApp** (cuando toque el primer bot real)
   - Meta Business + WhatsApp Cloud API. Un número/credenciales **por cliente**.

---

## B. Manejo de secretos (CRÍTICO — vendemos cybersec)

- Los secretos viven SOLO en `.env` local (gitignored). Nunca en el código.
- **Nunca** pegar tokens/keys en Discord en texto plano.
  - Para compartir un secreto entre los dos: gestor de contraseñas compartido
    (Bitwarden/1Password) o mensaje cifrado de un solo uso.
- `.env.example` se mantiene actualizado con las **claves** (sin valores).
- Si un secreto se filtra: **rotarlo de inmediato** y avisar en `#seguridad`.

---

## C. Flujo de trabajo diario

```
1. git pull origin main
2. git checkout -b feat/<lo-que-hago>
3. ...trabajar (con Claude Code; lee CLAUDE.md)...
4. git commit -m "mensaje claro en imperativo"
5. git push -u origin feat/<lo-que-hago>
6. Abrir PR → la otra persona + Agente Code Review revisan
7. Merge a main → Vercel despliega
```

- **Una rama por tarea.** Ramas cortas, PRs chicos.
- Cada PR que cambia una decisión **actualiza `CLAUDE.md` en el mismo PR**.
- Tareas y prioridades en **GitHub Projects** (no usar otra herramienta).

---

## D. División de trabajo sugerida (2 personas)

Opción simple para arrancar — **por capa**:

- **Persona A:** Agentes 01 Intake + 02 Web + 03 Bot (producción de entregables).
- **Persona B:** Agentes 04 Code Review + 05 Pentest + 06 QA (seguridad/calidad) +
  posicionamiento/ventas.

Así B revisa lo que produce A → malla natural de calidad. Se puede rotar.

---

## E. Definición de "listo" (Fase 1)

El ambiente está listo cuando:
- [ ] Repo creado, `main` protegida, ambos con acceso.
- [ ] Discord con `#dev` recibiendo eventos de GitHub.
- [ ] `.env` local de cada uno funcionando; `.env.example` al día.
- [ ] Vercel conectado al repo.
- [ ] Perfil de ejemplo (`clients/_example`) corre por el pipeline a mano de punta a punta.
