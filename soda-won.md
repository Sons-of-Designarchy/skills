---
name: soda-won
description: Lead → proyecto activo. Checklist para cuando un cliente aprueba una cotización: ClickUp (won, carpeta, PLANNING, epic, fases con fechas), project.json + timeline, cobros, kickoff y materiales. Usar cuando Dan diga "se aprobó", "ganamos", "pásalo a proyecto activo".
---

# Soda Won — de lead a proyecto activo

**Trigger:** `/soda-won <cliente>` o "se aprobó la cotización de X", "pásalo a proyecto activo".

Regla: la tarea del lead en **Nuevos Leads** es el registro único. Nunca se recrea. Detalle de cada paso de ClickUp en `soda-quote.md` → Step 5.

## 0 · Confirmar qué se aprobó (en chat, 1 línea)
Versión aprobada, precio final (MXN + IVA), fechas de pagos, arranque, primer entregable, cierre. Sale de la cotización en `quotes/<slug>/`. La cotización enviada **no se edita** (artifact o PDF): se queda como está.

## 1 · ClickUp — el lead
- Status → `won`.
- Opportunity = total MXN sin IVA. Notes = versión aprobada + total. Next Step = "Kickoff".

## 2 · ClickUp — carpeta del cliente
- Space **Clientes CS 2026** (`90138980015`): carpeta `<Cliente>` con listas `EPICS`, `PROJECTS`, `MINUTAS`. Cliente existente → reusar.

## 3 · ClickUp — PLANNING
- Agregar la tarea del lead al board **PLANNING** (`1400400000002254`) con *add task to list*. **No** moverla (falla por statuses).
- Esa tarjeta es el epic.

## 4 · Epic — descripción
- Arriba: **Todo lo que tenemos** (cotización HTML + PDF, artifacts, Figma, minutas, grabaciones).
- Luego: precio final, pagos, fechas, fases, contexto.
- `start_date` = arranque · `due_date` = cierre acordado. **Esa fecha no se mueve.**

## 5 · Fases en PROJECTS
- Una tarea por fase de la cotización: `01 · …`, `02 · …`. Primera `next up`, resto `backlog`.
- Cada una con `start`/`due`, tag `fase`, ligada al epic y con "Epic: [nombre](url)" en la primera línea.
- Hitos del cliente (aprobaciones, materiales, primer entregable) con tag `hito`.
- Última: `NN · 🚀 MEGACIERRE · <entrega> <fecha>`, urgente, due = cierre.
- Lo que aparezca después del arranque → tarea `post-launch`, nunca dentro del cierre.

## 6 · Cobros
- Una tarea `hito` por pago: `💰 Pago N · $X + IVA`, due = fecha del pago. Asignada a Karla.
- Avisar a Karla para facturar (flujo en soda-finances → Casa-Soda-Ops-SKILL).

## 7 · Portal / timeline
- `cp quotes/prudence/project.json quotes/<slug>/project.json` y llenarlo con los IDs de ClickUp.
- `node portal/build-timeline.mjs <slug>` → `quotes/<slug>/entregables/timeline.html` (ver `soda-portal.md`).

## 8 · Kickoff y materiales
- Sitios web: 4 artifacts (Timeline, Brief creativo, Mapa y contenido, Brief técnico) → `soda-quote.md` Step 6.
- Branding: Timeline + checklist de lo que da el cliente (accesos, fuentes, testimonios, datos).
- Link de **Soda Intake** para materiales (Step 7). Password en mensaje aparte.
- Contrato: plantilla pendiente (Karla).

## 9 · Cerrar el loop
- Responder a Dan en 2-3 líneas con links: epic, fases, timeline.
- Commit en rama, nunca en `main`.

## Hecho con
- **EasyBroker — Brand Lift Lean** (23 dic 2026): v2 Lean, $60,000 + IVA (F&F −$15k), arranque 15 dic, primer entregable 7 ene, cierre 30 ene. Pagos 5 ene y 30 ene, $30k c/u.
