# Learn Land — Project Guide

Part of the Casa Soda skill set. Load alongside `/soda-front` for Dan's workflow, design principles, and communication style.

> Missing `/soda-front`? Run `bash ~/projects/soda/skills/setup.sh` to install/update all Casa Soda skills.

Learn Land runs on the **Casa Soda account** (`hola@casasoda.com`), never the Yardzen one. See RULE −1 in `/soda-front`.

---

## Client

| | |
|---|---|
| Client | Jorge |
| Project | **Learn Land** — online AI video editor |
| Owner at Soda | Dan |
| Contact | Jorge — TODO: email / WhatsApp / preferred channel |
| Company / legal name | TODO |

> TODO confirm: is this the same Jorge as Fawnroad (he wrote Fawnroad's `docs/specs/*/user-stories.md`)? If yes, Learn Land is a new project for an existing client and lives next to his existing records; if not, it is a new client.

## What it is

An online AI video editor. **The software is already built**, but it has **no user flows and no simple app experience**: the features exist, there is no clear path through them for a user.

Soda's job is not to rebuild the engine. It is to give the existing product a shape a user can follow:

1. **Phase 1 — Map.** Inventory every feature that exists today and map it into clear user flows (current state).
2. **Phase 2 — Simplify.** Design a simple app on top of those flows: proposed flows, information architecture, wireframes, UI.

## Scope

In scope (2 weeks):
- Access + inventory of the existing software
- Current-state user flows (everything the product can do today, as flows)
- Proposed / simplified flows
- Information architecture of the simple app
- Wireframes of the simple app
- UI design of the simple app
- Review with Jorge + handoff

Not in scope unless Jorge and Dan agree otherwise (TODO confirm):
- Backend / AI engine changes
- Frontend implementation of the new app (Phase 3?)
- Branding

## Timeline

| Date | Milestone |
|---|---|
| 2026-12-01 (Tue) | Kickoff + accesos. Start mapping current flows (Phase 1, day 1) |
| 2026-12-01 → 12-03 | Feature inventory + current flows |
| 2026-12-04 → 12-08 | Proposed / simplified flows + information architecture |
| 2026-12-08 → 12-11 | Wireframes |
| 2026-12-11 → 12-15 | UI design |
| 2026-12-15 (Tue) | Review with Jorge + handoff |

Dates are the contract (see `/soda-quote` Step 5): new scope after kickoff goes to a `post-launch` task, not into the 15 Dec delivery.

## How to work on it

Same process Dan uses for Fawnroad flows:

1. Start from the product as it is. Click through every screen of the live/staging app and write down what it does, before proposing anything.
2. One flow at a time: name it by the user's goal ("Subir un video y exportarlo con subtítulos"), not by the screen.
3. For each flow: entry point → steps → decision points → end state → what breaks or confuses.
4. Current flows first, proposed flows second. Never mix them on the same board.
5. Screenshot every state of the existing app with `/screens` once the URL and a login exist.
6. Wireframes before UI. UI follows `/soda-front` (Typography component, tokens, 1px borders).

Deliverables live in (TODO: confirm with Dan) a Figma file / FigJam board for flows, linked from the ClickUp epic.

## Stack / repo / environments

Everything below is unknown today. **Do not invent it** — fill it in when Jorge sends it.

| | |
|---|---|
| Repo | TODO |
| Stack | TODO |
| Production URL | TODO |
| Staging URL | TODO |
| Test credentials | TODO (never in this file — 1Password / `.env.local`) |
| Figma / design files | TODO |
| Existing docs / specs | TODO |
| Analytics | TODO |
| Where tasks live on Jorge's side | TODO |

## ClickUp

Pattern (from `/soda-quote` Step 5): sales record in **Soda Ventas → Nuevos Leads** (`901324607712`), status `won` → added to **PLANNING** (`1400400000002254`) as the epic → client folder in **Clientes CS 2026** (`90138980015`) with lists `EPICS`, `PROJECTS`, `MINUTAS` → one task per phase in `PROJECTS` (`01 · …`).

| Thing | ID |
|---|---|
| Lead / epic task | TODO — not created yet (ClickUp API token was invalid on 2026-12-01) |
| Folder | TODO |
| EPICS list | TODO |
| PROJECTS list | TODO |
| MINUTAS list | TODO |

Seed tasks for `PROJECTS` (Dan, 2026-12-01 → 2026-12-15):

| # | Task | Dates |
|---|---|---|
| 01 | Kickoff y accesos (repo, staging, credenciales, Figma, docs de Jorge) | 12-01 |
| 02 | Inventario de features del software actual | 12-01 → 12-02 |
| 03 | User flows: mapear flujos actuales | 12-01 → 12-03 |
| 04 | User flows: flujos propuestos / simplificados | 12-04 → 12-05 |
| 05 | Arquitectura de información de la app simple | 12-05 → 12-08 |
| 06 | Wireframes app simple | 12-08 → 12-10 |
| 07 | Diseño UI app simple | 12-10 → 12-14 |
| 08 | 🚀 MEGACIERRE · Revisión con Jorge y handoff 15 dic | 12-15 |

## Open questions — what we still need from Jorge

- [ ] Access to the existing software: production + staging URLs and a test account
- [ ] Repo access (GitHub/GitLab?) and the stack
- [ ] Any existing docs, specs, roadmaps or feature lists
- [ ] Figma / design files, brand assets (logo, colours, type), if any
- [ ] Who the user is: target audience, main use cases, 2–3 real example projects
- [ ] Analytics or usage data: which features people actually use
- [ ] What "simple app" means for him: web only? mobile? replace the current UI or sit on top of it?
- [ ] Who builds Phase 2 after design (his team, Soda, TBD)
- [ ] Commercial terms: price, plan, anticipo, and whether this is a new quote or part of an existing agreement
- [ ] Preferred channel + meeting cadence for reviews
