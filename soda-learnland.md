# Learn Land — Project Guide

Part of the Casa Soda skill set. Load alongside `/soda-front` for Dan's workflow, design principles, and communication style.

> Missing `/soda-front`? Run `bash ~/projects/soda/skills/setup.sh` to install/update all Casa Soda skills.

Learn Land runs on the **Casa Soda account** (`hola@casasoda.com`), never the Yardzen one. See RULE −1 in `/soda-front`.

---

## Client and product

| | |
|---|---|
| Client | Jorge (code: backend, AI engine, features, data model, API) |
| Brand and PM | Saga (brand, narrative, tone and voice, quality, project management) |
| Product | **animOS**: Learn Land's operating system for AI animation in the browser. A director takes an episode from script to finished video; AI generates, a human approves. |
| Soda | Dan (product lead, flows, UI, frontend). Karla (QA) and Said (design QA) part time from Dec 7. |

## Repos

| Repo | What | Visibility |
|---|---|---|
| `Subject-to-Change-Co/animos-app` | The work: UI system rules, copy deck, layouts (wireframes), project context, questions for Jorge. Start here. | Private, client org (Dan is admin) |
| `Sons-of-Designarchy/learnland-internal` | Soda only: budget, internal calls, our reviews. Never copy into the client repo. | Private |
| `Subject-to-Change-Co/animos-comfy-pipeline` | Jorge's ComfyUI render pipeline (Python). Reference only. | Private, client org |

Local paths on Dan's machine: `~/projects/soda/learnland/animos-app`, `~/projects/soda/learnland/soda-internal`.

## Timeline

| Date | Milestone |
|---|---|
| Dec 1 | Kickoff, artifact review with Jorge and Saga |
| Dec 1 to 4 | Dan alone: full user flow, screens and patterns, first prototype |
| Mon Dec 7 | Meeting with Jorge. Karla and Said join |
| Dec 7 to 11 | Expand, test, connect to Jorge's backend, full MVP feature list |
| Dec 11 | Prototype to the client |
| To Jan 4 | Depth and more roles |

Daily short check-in with Jorge.

## Decisions so far

- Design everything with **full access** (director or admin). Roles (admin, producer, director, art lead, artist, editor, music lead, viewer) come later as visibility flags on the same screens.
- Episode process: Brief and script, Cast, Board, Timeline, Delivery. The show holds shared context (characters, locations, asset library); episodes use it.
- Feel: Wise simplicity, Duolingo friendliness, Headspace calm. CapCut and Vimeo for editor and review. One job per screen, one primary action, nothing custom in views.
- Base design system: PerfectlyRad tokens (`~/projects/soda/perfectlyrad`). Light only, wireframe mode, add things little by little.
- Decisions use backend names: Approve, Request changes, Reject. Statuses map to backend states (see `ui-system/copy-deck.md` in the client repo).
- Recommended layout: `layouts/6-animos/` (Calm focus home, compact stepper, review with right rail).

## How to resume

1. `gh repo clone Subject-to-Change-Co/animos-app` and read `README.md`, then `ui-system/*.md` and `context/questions-for-jorge.md`.
2. Open `layouts/index.html` in a browser.
3. Next steps: Dan approves the rules sheets and the layout, Jorge answers the top questions (animOS API spec, separate frontend or his Next app, status after request changes, stage field, who locks picture), then build the UI system for real and the app on Jorge's stack (Next.js 16, React 19, Tailwind 4).

## Rules for this project

- Client confidential material (Jorge's docs, API, client prototype) stays in the client repo, never in this public skills repo.
- Soda rates, budget and internal notes stay in `learnland-internal`.
- Publish review artifacts after every change; Dan reviews live.
