---
name: soda-won
description: Lead → proyecto activo. Checklist para cuando un cliente aprueba una cotización: ClickUp (won, carpeta, PLANNING, epic, fases con fechas), project.json + timeline, cobros, kickoff y materiales. Usar cuando Dan diga "se aprobó", "ganamos", "pásalo a proyecto activo".
---

# Soda Won — de lead a proyecto activo

**Trigger:** `/soda-won <cliente>` o "se aprobó la cotización de X", "pásalo a proyecto activo".

**Regla de oro: el dinero no sale de Soda Ventas.** Clientes CS 2026 (Tablero General, PLANNING) lo ve todo el equipo: ahí no va precio, pagos, cotización ni PDF. La tarea del lead en **Nuevos Leads** es el registro de venta (privado) y nunca se recrea; el equipo trabaja contra un **epic operativo** aparte, sin precio.

## 0 · Confirmar qué se aprobó (en chat, 1 línea)
Versión aprobada, precio final (MXN + IVA), fechas de pagos, arranque, primer entregable, cierre. Sale de la cotización en `quotes/<slug>/`. La cotización enviada **no se edita** (artifact o PDF): se queda como está.

## 1 · ClickUp — el lead
- Si el lead no existe en Nuevos Leads (pasó con EasyBroker), crearlo ahí directo en `won`.
- Status → `won`.
- Opportunity = total MXN sin IVA. Notes = versión aprobada + total. Next Step = "Kickoff".

## 2 · ClickUp — carpeta del cliente
- Space **Clientes CS 2026** (`90138980015`): carpeta `<Cliente>` con listas `EPICS`, `PROJECTS`, `MINUTAS`. Cliente existente → reusar (EasyBroker usa `Tasks` en lugar de `PROJECTS`).
- La tarjeta del lead también se agrega a la lista `EPICS` del cliente.

## 3 · Epic operativo (sin precio)
- Tarea nueva en la lista `EPICS` del cliente, status `on going`, y agregarla a **PLANNING** (`1400400000002254`) con *add task to list*.
- La tarjeta de venta **no** se agrega a PLANNING ni a EPICS.
- Descripción: arriba **Todo lo que tenemos** (brief, kickoff, Figma, minutas, artifacts de trabajo). Luego objetivo, quién dirige/ejecuta/aprueba, fechas, fases, reglas de trabajo.
- `start_date` = arranque · `due_date` = cierre acordado. **Esa fecha no se mueve.**

## 4 · Registro de venta (Soda Ventas)
- Descripción del lead: link al epic operativo, cotización (HTML + PDF), precio final, precio por fase, pagos.
- Los pagos van como subtareas del lead (paso 6).

## 5 · Fases en la lista FASES
- Lista `FASES` en la carpeta del cliente (fases, hitos, MEGACIERRE). Es la fuente del timeline; no sale en el Tablero General.
- Una tarea por fase de la cotización **aprobada** (no de otra versión ni del template completo): `01 · …`, `02 · …`, **sin precio en el nombre**. La fase en curso `on going`, resto `backlog`.
- Cada una con `start`/`due`, tag `fase`, y "Epic: [nombre](url del epic operativo)" en la primera línea.
- Hitos del cliente (aprobaciones, materiales, primer entregable) con tag `hito`.
- Última: `NN · 🚀 MEGACIERRE · <entrega> <fecha>`, urgente, due = cierre.
- Lo que aparezca después del arranque → tarea `post-launch`, nunca dentro del cierre.

## 5b · Tareas del día → Tablero General
- Viven en la lista de trabajo del cliente (`PROJECTS` / `Tasks`) como **tareas principales**, nunca subtareas: el board tiene subtareas colapsadas y no las muestra como tarjetas. Subtareas = solo pasos dentro de una tarea.
- Toda tarea lleva el campo **Epic** (relación de lista → `EPICS` del cliente) apuntando al epic operativo. Crear el campo en la lista de trabajo al ganar el cliente (field.create, `type: list_relationship`, `type_config.subcategory_id` = lista EPICS).
- Quien ejecuta debe poder arrancar al día siguiente sin preguntar: tareas para **su primer bloque de horas**, cada una con estimado y "hecho =". La primera siempre es "Leer el proceso": nombra cuál proceso aplica y cuál NO. Sin precio ni link a la cotización.
- Status `this sprint` → columna del **Tablero General** (`4-90138980015-2`). El space no tiene `next up`; `this sprint` es el equivalente.
- Agregar `EPICS`, `MINUTAS` y `FASES` del cliente al filtro "Location NOT ANY" del Tablero General. ⚠ `view.update` borra todo lo que no mandes (agrupación, orden y **los campos de las tarjetas**). Antes de tocarla, leer la vista completa (`columns`, `grouping`, `sorting`, `filters`, `settings`) y mandarla entera con el cambio. Tarjetas del Tablero General: prioridad, asignados, fecha límite, tags y "PM's - Asignado a Revisión" (`cf_5bf9311c-…`); copia de referencia en la vista "Tablero General Sin - SODA" (`2ky3mh68-18673`). Filtro de status: `{"field":"status","op":"NOT","values":["minutes","done this quarter","won","done"]}`. Con `NOT ANY` el board se queda vacío. Mejor hacer filtros desde la interfaz (Claude in Chrome → Filter → Save view) y solo leer la vista por API. Releer al final.

## 6 · Cobros (solo en Soda Ventas)
- Una subtarea del lead en Nuevos Leads por pago: `💰 Pago N · $X + IVA`, due = fecha del pago, asignada a Karla. Nunca en Clientes CS 2026.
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
- **EasyBroker — Brand Lift Lean** (23 dic 2026): v2 Lean, $60,000 + IVA (F&F −$15k), arranque 15 dic, primer entregable 7 ene, cierre 30 ene. Pagos 5 ene y 30 ene, $30k c/u. Venta [17tn049u5bc](https://app.clickup.com/t/17tn049u5bc) (Ventas) · epic operativo [17tn049u5bz](https://app.clickup.com/t/17tn049u5bz) · FASES `1400400000019335` · campo Epic `f1e1f0f3-30a5-412c-ae32-88eabc60c24f`. Primer bloque de Val (24 dic, 4 h): leer proceso → 2 rutas de imagotipo → paleta + tipografía → dejar para revisión.
