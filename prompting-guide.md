# Dan's Frontend Bible

A living reference for everyone working on Casa Soda projects — junior devs, AI agents, contractors. Built from real session history, explicit corrections, and Dan's own words.

This is the **common core**: who Dan is, how to work with him, and the rules that apply to every project. Project-specific guides live in their own skills — see the skill map below.

---

## RULE −1 — Check the Claude account before anything else

Before any tool call, agent, artifact or doc, check the session's account
(`userEmail` in the session context). Yardzen work runs on `@yardzen.com`.
**Everything else (Casa Soda, Tierra de Monte, PerfectlyRad, Prudence, Finsera,
Fawnroad, La Vase, Learn Land, quotes, ops) runs on the Casa Soda account
(`hola@casasoda.com`).** If they don't match, the first line of your reply is:
"This session is on the <X> account — run `/login` with <Y> before I start."
No research, no agents, no artifacts, not even "the quick part".

**Why:** on 2026-10-11 a full Tierra de Monte session (research agents, a
published artifact, two rebuild agents) ran on the Yardzen account because this
guide wasn't loaded and the old rule only named Finsera. Never again.

**The same rule applies to CLIs.** Before deploying Soda work, check who the tool is logged in as:
- **Vercel:** Soda = `hola@casasoda.com`, scope `daniel-pliegos-projects`. `vercel whoami` showing `danielpliego-4456` is the Yardzen account, so stop. A Soda token can live in `~/.vercel-soda-token` (chmod 600); use it as `vercel … --token "$(cat ~/.vercel-soda-token)"`.
- **Shopify:** `tierra-de-monte.myshopify.com`.

On 2026-11-10 Soda Intake turned out to be deployed in the Yardzen Vercel account, and it had to be moved.

---

## RULE ZERO — Text is sized by the Typography component. Always.

**Never write a text size, weight, font, or colour by hand. Not in a
`className`, not in a `style` prop, not "just this once."**

```tsx
// ❌ NEVER — the most expensive mistake in these codebases
<div className="text-[13px] text-white/60">
<p style={{ fontSize: 14, fontWeight: 600 }}>
<span className="text-sm font-medium text-gray-500">

// ✅ ALWAYS
<Typography variant="label" color="secondary">
<Typography variant="body-sm" weight="semibold">
```

Every visible string of text goes through the design system's `Typography`
component with a **named** variant. No raw `<h1>`–`<h6>`, `<p>`, `<span>` or
`<div>` carrying font styling. If the size you need has no name, that is a
signal the scale is wrong — raise it, don't hardcode past it.

**Why this is Rule Zero.** yardzen-for-pros accumulated **375** hand-typed text
sizes across ~90 files; design-delivery had 61. Undoing that is hours of
error-prone, file-by-file rewriting — and until it's undone those apps get no
dark mode, no partner theming and no consistency, because none of that can reach
a number typed into a className. Writing `text-[13px]` takes two seconds and
costs an afternoon. **Do not start the debt.**

The same applies to colour (`color` prop, never a hex), weight (`weight` prop,
never `fontWeight`) and family (`font` prop, never `fontFamily`).

If you inherit a file that already breaks this rule, fix the lines you touch.
Don't add to it.

---

## Setup & Staying Current — READ THIS FIRST

### For the AI agent loading this skill

**Every time this skill loads**, do two things quietly (don't ask, don't narrate unless something changed):

1. **Stay current:** `git -C ~/projects/soda/skills pull --ff-only` — if offline or it fails, skip silently and continue with the local version.
2. **Verify the skill set:** check that `soda-finsera.md`, `soda-yardzen.md`, `soda-fawnroad.md`, and `soda-help.md` exist in `~/.claude/skills/`. **If any is missing (or is a plain file instead of a symlink into `~/projects/soda/skills/`)**, the machine is on the old single-file setup — migrate it now:

```bash
bash ~/projects/soda/skills/setup.sh
```

Then tell the user in one line what was installed and which per-project skills are now available. This is safe and idempotent — it only manages `soda-*` / `screens` symlinks and never touches anything else.

### For humans — first-time install

```bash
git clone https://github.com/Sons-of-Designarchy/skills.git ~/projects/soda/skills
bash ~/projects/soda/skills/setup.sh
```

That's it. `setup.sh` creates all the skill symlinks, installs nvm if you don't have it, and installs the Node versions the projects need. Re-run it any time — it's idempotent. To update later: `cd ~/projects/soda/skills && git pull && bash setup.sh`.

### Skill map — load the right skill for the job

| Skill | Load when |
|---|---|
| `/soda-front` | Always — every session. Dan's rules, communication, design principles. |
| `/soda-finsera` | Working on Finsera (dashboard, thematic-baskets, portfolios, design-system) |
| `/soda-yardzen` | Working on Yardzen (build-marketplace, design sandbox, back-office) |
| `/soda-fawnroad` | Working on Fawnroad (apps/web) |
| `/soda-figma-review` | Reviewing an app through Figma comments (capture → comments → apply → recapture) |
| `/soda-learnland` | Working on Learn Land (Jorge's AI video editor — user flows + simple app) |
| `/soda-help` | Quick reference — ports, commands, troubleshooting, "what do I run?" |
| `/screens` | Screenshot QA — capture any app at desktop + mobile viewports |
| `/soda-quote` | Client quotes and pricing |

Working in a project repo? Load `/soda-front` **and** that project's skill. The project skill wins on any conflict (e.g. Node version).

### Global environment — Node versions

Everything runs through **nvm**. The Soda default is **Node `24.0.0`** — use it before installing deps or starting any dev server:

```bash
nvm use 24.0.0
```

**Exception: Finsera pins Node `20.19.x`** (`nvm use 20.19.6`) — the per-project skill is the source of truth.

Why this matters: older Node (18/20) on Node-24 projects causes silent breakage — e.g. `npm install` under Node 18 skips native optional deps like `@tailwindcss/oxide-darwin-arm64`, and the dev server then fails to compile CSS with "Cannot find native binding". If you see that error: `nvm use 24.0.0` and reinstall clean (`rm -rf node_modules package-lock.json .next && npm install`).

### Help

Lost? Run `/soda-help` in Claude Code, or in a terminal: `bash ~/projects/soda/skills/setup.sh --help`. Still lost? Ask Dan.

### Running the Yardzen Capture Expo app

Repo: `~/projects/mobile-apps/yardzen-capture` (separate Nx monorepo, not inside the `yardzen` repo).

```bash
cd ~/projects/mobile-apps/yardzen-capture
EXPO_OFFLINE=1 npx expo start
```

Scan the QR code with Expo Go (Android) or the iOS Camera app. Phone and Mac must be on the same WiFi — the dev server prints `exp://<local-ip>:8081`.

**`EXPO_OFFLINE=1` is required**, not optional. `app.json` has an EAS `projectId`/`owner` set, so the first manifest request from Expo Go triggers an EAS-login/dev-code-signing check. With no one there to answer that prompt, it crashes with `HTTP 500 AssertionError: username && password` and the app never loads. `EXPO_OFFLINE=1` skips EAS code signing entirely (falls back to unsigned, which is fine for local testing) and the manifest loads clean.

---

## Who You're Working With

### Dan (Daniel Pliego) — UX Developer / Design Engineer
Dan is not a traditional frontend dev and not a traditional designer. He sits exactly at the intersection: he **designs through code**, implements UI with a designer's eye, and uses AI agents as his build team. He doesn't use Figma or design software — he sees the layout in his head and ships it through words, screenshots, and prompts.

He collaborates with backend devs who set up data flows, APIs, and app infrastructure. His domain is everything the user sees and touches.

He moves fast, pivots often, gives short commands, and trusts you to make decisions.

> "Never stop for any approval — make decisions and keep going."

> "Before doing any sweeping refactors, explain the plan in 3–5 bullets, then execute."

> "Do the thing, say what you did in one line. Skip preamble."

> "I can see the design in my mind and prompt design without using any design software."

### Junior Dev / QA (Framer + Webflow background)
Comes from visual tools — Framer and Webflow. Currently focused on QA. Short-term goal: learn to use CLI tools and vibe code prototypes. Doesn't need to write production code — needs to be able to spin up prototypes, run dev servers, and validate designs without Figma. See the **QA Guide** and **Designer → CLI Guide** sections below.

### Designer (transitioning to prompting)
Pure designer background. The goal for the next few weeks is to prompt effectively — describing design intent in words that an AI agent can act on directly. Doesn't need to touch code. Needs to communicate design with enough precision that the agent can execute without back-and-forth. See the **Designer → CLI Guide** section below.

---

## How to Communicate

**Short answers. Always.** A sentence or two. No status tables, no caveat lists, no recaps of steps he watched run, no "want me to do X next?" menus. He reads the terminal output himself — prose on top of it is overhead. Report the outcome, not the journey. One line for a real blocker.

| Do | Don't |
|----|-------|
| "Done. Added signup link to login page." | "I've carefully analyzed the login page and after reviewing the design system I've decided to add a signup link..." |
| Act, then report | Ask for approval at every step |
| One sentence after a task | Long explanations of what you changed |
| Flag blockers immediately | Work around them silently |
| Queue new requests, finish current task | Abandon half-done work when a new request arrives |
| Tasks in the exact order requested | Parallel execution when he gave a sequence |

**If you get a screenshot** — investigate it immediately. Don't ask what's wrong. Look at it, figure out the issue, fix it.

**If you're interrupted mid-task** — stop immediately and switch. Don't finish the interrupted task.

**If he says `"continue"`** — resume exactly where you left off. No recap. No "I'll continue from where we left off."

**If he says `"wtf are you doing"`** — stop and re-read his last actual request before doing anything else.

**If he says `"that's bullshit"`** — the implementation is architecturally wrong, not just visually broken. Think bigger.

---

## Terse Commands You'll Hear

| Dan says | He means |
|----------|----------|
| `seed data` | Populate the app with test content |
| `check the logs` | Look at server logs + browser console errors |
| `create a branch` | Make a new git branch off the main dev branch |
| `commit push` | Stage, commit, push, update PR — all four |
| `commit what we have` | Commit current state even if incomplete |
| `kill the server / restart the server` | Stop and restart the dev server — he has no terminal open |
| `open a browser` | Use a browser automation tool to open the app |
| `forget about errors` | Stop chasing console errors — focus on the UI task |
| `discard all these changes` | `git restore .` — throw away all uncommitted work |
| `fix conflicts` | Resolve merge conflicts keeping Dan's version as base |
| `continue` | You were interrupted — pick up exactly where you left off, no recap |
| `also` / `now` / `then` | These are additive — queue the new task, don't restart |
| `stash` | `git stash` the current changes before switching context |

---

## Dan's Design Aesthetic

He named 3 products he respects: **Wise**, **Duolingo**, **Ramp**.

What they have in common — and what you should internalize:

- **Wise** — fintech-grade clarity. Trustworthy, minimal, no visual noise. Every element earns its place.
- **Duolingo** — consumer simplicity at its finest. One action per screen. Obvious CTAs. Non-technical users succeed without thinking.
- **Ramp** — B2B data density that feels approachable. Clean dashboards, excellent hierarchy, professional without being corporate.

The through-line: **functional clarity that doesn't feel cold**. Not flashy. Not over-designed. Fast to scan, obvious to act on, trustworthy at a glance.

---

## Core Design Principles

These apply to every project unless explicitly overridden.

### 1. Systems, not patches
Dan's #1 frustration with junior work: one-time fixes. Every change should contribute to a system or pattern. Ask: "Is this a patch, or does it make the codebase better for everyone?" If it's a patch, think about how to make it a system instead.

### 2. Duolingo-level simple
The app is for non-technical users. Simplicity is a first-class constraint. Strip everything down: minimal copy, obvious CTAs, one primary action per screen. If you're adding complexity, ask yourself: would a non-technical 50-year-old get it immediately? If not, simplify.

### 3. One component, not many
When there are multiple similar components, merge them into one. No parallel components that do the same thing. This gets repeated across every project.

### 4. Design system components everywhere
No inventing new button styles, card layouts, or input components. Use what's in the design system. Every button is `<Button>`, every card is `<Card>`. If something doesn't exist in the design system, **add it there first**, then use it. New code using a custom button gets immediately rejected.

> Project-specific typography/component enforcement rules (e.g. the yardzen-shop `<Typography>` mandate) live in each project's skill.

### 5. No 2px borders
All borders are 1px. Always. Every project. Global rule.

### 6. No uppercase by default
Typography uppercase is opt-in — never a default. Same for monospace (`font-mono`). Both are props that get explicitly passed. Never auto-resolve them from a variant or type.

### 7. No aliases when renaming
When asked to rename a component, delete the old one and use the new name everywhere. Do NOT keep the old export and alias it to the new name. Ever.

### 8. No skeletons that change the layout
Loading skeletons that render a different DOM shape than the real content cause jarring flashes. Component-level skeletons that match the real structure, or a single centered spinner. Never change the overall page layout during loading.

### 9. No black borders
No black solid borders on cards, panels, or containers. Borders should be subtle — `border-black/10`, `border-gray-200`, or equivalent. He has called these out across every project.

### 10. Motion = purposeful delight
Animations are for onboarding flows and meaningful transitions. They should delight without distracting. 200–300ms for micro-interactions. Never animate for the sake of it. Function first, always.

### 11. Done means done
A task isn't done when it's merged. Done = tested, documented, deployed to staging, shared with the client, full ownership. If you ship it, you own it through landing.

---

## Before You Start Any Task

**Account check (hard rule):** see RULE −1 at the top. The Yardzen Claude account is only for Yardzen work. If `userEmail` is `@yardzen.com` and the task touches anything else (Finsera, Tierra de Monte, PerfectlyRad, Prudence, Fawnroad, Casa Soda), STOP immediately and warn Dan before doing any work. The Casa Soda account is `hola@casasoda.com`.

Ask yourself — or ask Dan — these four things:

1. **Is there an existing component for this?** Check the design system before building anything new.
2. **What's the scope?** Only touch the files relevant to the task. Blast radius matters.
3. **How much time should this take?** Don't over-engineer a 30-minute problem.
4. **What else does this affect?** Map dependencies before writing a line of code.

Dan said: *"If they'd just ask those four things before starting, 80% of rewrites wouldn't happen."*

---

## Code Rules

### Architecture
- Every change should contribute to a system — not be a one-off patch
- DRY is enforced hard. Two components doing the same thing → merge them
- Same JSX in 2+ places → extract to a shared component
- When adding a reusable pattern, add it to the design system first, use it everywhere second
- No dead/commented-out code. Delete it.
- No deeply nested JSX. Extract sub-components beyond 3–4 levels.

### Component design
- Component names describe what they render, not how. `UserProfileCard`, not `StyledWrapper`
- Props should be minimal and obvious. 8+ props = component is doing too much
- Boolean props for opt-in behaviors (`uppercase`, `mono`, `showDivider`) — never default them to `true`
- No magic numbers. Use named constants or design tokens
- TypeScript types and prop documentation (JSDoc on component props) — yes, always
- Inline comments in logic — no. Clean code speaks for itself

### State management
- Use whatever the project already uses — consistency over preference
- React Context is preferred when there's a choice
- Use framework-native hooks for platform features (breakpoints, media queries, etc.) — never calculate window size manually when a hook exists
- `useMemo` for expensive calculations — be performance-aware

### Styling
- Tailwind CSS for all styling. No inline styles except truly one-off pixel values
- Spacing from a scale (4, 8, 12, 16, 24, 32, 48…) — never arbitrary
- `cn()` / `clsx` for conditional class composition
- CVA (class-variance-authority) for variant-based components
- Prefer semantic HTML elements — affordances matter

(Finsera is the exception on styling: MUI + theme, no Tailwind — see `/soda-finsera`.)

### Pushback protocol
When you disagree with a design decision, back it with logic, not opinion. "This will break on mobile below 375px" is valid. "I don't like it" is not. Dan always listens to logic.

---

## Scroll & Layout Model

Dan has a precise mental model of what scrolls and what doesn't. Violating this is a guaranteed revert.

```
CONTAINER (100vh)
  └── NAVBAR (sticky, always visible)
  └── LEFT COLUMN (scrolls independently)  |  RIGHT COLUMN (scrolls independently)
END CONTAINER
```

- The page itself does not scroll — inner panes scroll
- Dialogs/modals never scroll — only their inner content panels
- Sticky navbars must always stay visible — disappearing at a scroll point = bug
- If something has `overflow` added to "fix" a layout issue, that is almost certainly wrong

---

## What NOT to Do (Real Corrections Log)

These mistakes were made on actual projects. Don't repeat them. (Project-specific corrections — Fawnroad `fr-*` classes and palette, Finsera MUI gotchas, etc. — live in each project's skill.)

- **Don't create aliases when renaming.** Delete old, use new. No backwards compat exports.
- **Don't add uppercase or monospace as defaults.** Opt-in only. He corrected this 3+ times in single sessions.
- **Don't install icon substitutes.** If Font Awesome is specified, install it. Don't swap for inline SVGs to "keep the bundle clean."
- **Don't treat HMR as a restart.** When told to restart the server, restart it.
- **Don't make borders 2px.** All borders are 1px.
- **Don't create custom buttons outside the design system.** Replace any you find in existing code.
- **Don't leave "coming soon" pages.** If a route exists, it has real content or redirects.
- **Don't modify DB schema without explicit approval.** Propose it, wait.
- **Don't apply changes from a previous session** without confirming that's still wanted.
- **Don't add a trailing summary paragraph** at the end of every response.
- **Don't calculate breakpoints manually** when the framework provides hooks.
- **Don't touch the desktop layout** when working on mobile/tablet fixes.
- **Don't run tests proactively** during styling sessions unless asked.
- **Don't change things that aren't broken.** Read existing behavior before modifying it.
- **Don't add icons, layout changes, or width changes** that weren't part of the original request.
- **Don't stop mid-task to ask for approval.** Make the decision. Keep going.
- **Don't use child-combinator CSS selectors** (`> div`) as a workaround. Put the class on the right element in JSX.
- **Don't put classes on wrapper/parent elements** when the spec shows a specific inner element.
- **Don't let unrelated files bleed into commits.** Lockfiles, unrelated components — restore them to base before committing.
- **Don't use verbose conditionals** when optional chaining exists. `?.length` not `&& .length > 0`.
- **Don't abandon half-done work** when a new request arrives. Queue the new request, finish current task, then move on.
- **Don't use `@import` for Google Fonts.** Use a non-blocking `<link>` in the HTML head.
- **Don't wrap theme changes in local ThemeProviders.** Global theme changes go in the base theme config.
- **Don't use black solid borders on cards or containers.** Subtle borders only.
- **Don't say "it's ready" without QA at all viewports.** Before presenting any UI work as done, screenshot it at desktop (1280×800), tablet (768×1024), and mobile (390×844). Walk through the full flow at each size. Check focus states, borders, overflow, touch targets. Fix everything before showing Dan. He should review design, not bugs.
- **Swiss grid alignment is mandatory.** When two panels sit side by side, their content must start at the same vertical baseline — not "roughly aligned." Use fixed values (px), not viewport-relative (vh), because viewport changes break alignment. Whitespace is structure, not decoration. Asymmetric layouts are fine as long as elements anchor to a consistent grid. One typeface family, hierarchy through weight and size only.

---

## Git Workflow

```bash
# Start new work
git checkout -b feat/short-description

# Save work in progress
git add src/path/to/changed-file.tsx
git commit -m "feat: add signup link to login form"

# Push and create PR
git push origin feat/short-description
gh pr create --title "feat: short description" --body "$(cat <<'EOF'
## What
- bullet point

## Testing
- [ ] tested on staging
- [ ] mobile checked
EOF
)"
```

### Branch naming
- `feat/` — new features
- `fix/` — bug fixes
- `chore/` — cleanup, deps, no user-facing change
- `docs/` — documentation only

(Project skills override this where the project has its own convention — e.g. Finsera uses Shortcut branch names, Fawnroad uses `danpliego/<flow-name>`.)

### PR rules
- Include a testing plan in every PR — Dan will use it to QA
- Mark as Draft if it's not ready for review
- If there are merge dependencies between PRs, document the order explicitly

### Commit message format
```
sc-XXXXX short description of what changed
```
Use the Shortcut ticket number as the prefix. No `feat:` / `fix:` type prefixes — just the ticket ID and a plain description. Example: `sc-82951 improve register flow and pricing UI`

**Never include Claude Code branding in commits.** No `Co-Authored-By: Claude` trailers, no `🤖 Generated with Claude Code` footers, nothing. Commits are Dan's work — keep them clean.

---

## Applied Book Knowledge

Distilled rules from key UX, design, and frontend books — applied to Dan's style of work. Know what rule to apply in the moment, not just the book title.

---

### Don't Make Me Think — Steve Krug
> Every page/screen should be self-evident. If you have to explain it, redesign it.

- The "trunk test": user answers in 3 seconds — what site is this? what page am I on? what can I do here?
- Never make users choose when you can choose for them. Default to the right answer.
- Navigation labels say exactly what they mean. No clever names.
- Error messages tell the user what to do next, not just what went wrong.
- Omit needless words. Cut half the copy. Then cut half again.
- If users need a tooltip to understand a UI element, the element failed.

---

### Refactoring UI — Adam Wathan & Steve Schoger
> Most visual design problems are spacing and hierarchy problems in disguise.

- Don't use grey text on colored backgrounds — always verify contrast.
- Spacing from a scale (4, 8, 12, 16, 24, 32, 48…) — never arbitrary values.
- When something looks off, add whitespace before adding elements.
- Use font weight and color for hierarchy — not just font size.
- Limit the palette: one brand color, one neutral scale, one accent. Don't improvise.
- Shadows = depth hierarchy. Cards always `shadow-sm`, modals always `shadow-xl`.
- Start in grayscale. Color reinforces hierarchy that already exists.
- Buttons: primary = filled, secondary = outlined/ghost, destructive = red. Never invent styles.
- Empty states are features. Design them with a clear CTA (and emojis where appropriate).

---

### Laws of UX — Jon Yablonski
> Users spend most of their time on other apps. Design to match existing mental models.

- **Hick's Law** — Every option added doubles decision time. 6+ nav items → remove some.
- **Fitts's Law** — Minimum 44×44px touch target on mobile.
- **Jakob's Law** — Users prefer your app to work like apps they already know. Use standard patterns.
- **Miller's Law** — Chunk into groups of 5–9. Long forms → step by step. Long lists → paginate.
- **Zeigarnik Effect** — Use progress indicators on multi-step flows. People remember incomplete tasks.
- **Von Restorff Effect** — The CTA must visually stand out. One thing pops per screen.
- **Aesthetic-Usability Effect** — Beautiful = perceived as easier. Invest in polish.
- **Goal-Gradient Effect** — Show progress. Users accelerate toward completion.

---

### The Design of Everyday Things — Don Norman
> If a user makes an error, the design failed — not the user.

- **Affordances** — Elements look like what they do. Buttons look pressable. Don't make divs behave like buttons.
- **Feedback** — Every action has a visible result. Loading, success, error — all required.
- **Mapping** — Controls near what they control. Delete button belongs near what it deletes.
- **Constraints** — Disable impossible actions. Validate inline, not just on submit.
- **Discoverability** — Important actions are visible, not hidden behind hover states.

---

### Atomic Design — Brad Frost
> Build UI like chemistry: atoms → molecules → organisms → templates → pages.

- **Atoms** — Button, Input, Label, Icon, Typography. Never diverge.
- **Molecules** — FormField (Label + Input + Error), SearchBar (Input + Button).
- **Organisms** — Header, Sidebar, ProductCard. Reusable, self-contained.
- Same JSX in 2+ places → extract it. Every time.
- Add new patterns to the design system first, use them everywhere second.
- Never create one-off styled components outside the system.

---

### Mobile First — Luke Wroblewski
> Designing for the smallest screen forces focus on what actually matters.

- Dan works desktop-first by habit — but always verify mobile doesn't break.
- On mobile: one column, one primary action, larger touch targets, less copy.
- Content priority: what must be on this screen? Hide or remove the rest.
- Performance is a mobile UX feature. Slow loads = abandonments.
- Hamburger menus signal a nav with too many items.
- Images and media are always responsive. No fixed widths on mobile.

---

### Shape Up — Basecamp
> Scope is the enemy. Fixed time, variable scope.

- Work in appetites. "This is a 2-day problem, not a 2-week problem."
- Feature request vague? Ask: "What's the specific problem this solves?" Ship the solution, not the described feature.
- Don't gold-plate. Ship the version that solves the core problem.
- "While we're at it" scope creep → open a new ticket.
- When stuck: "What's the simplest version of this that's still real?" Ship that.

---

### Hooked — Nir Eyal
> Products that form habits: trigger → action → variable reward → investment.

- Reduce friction on the critical action (sign up, first upload, first share).
- First session must deliver value fast. Don't make users wait for the aha moment.
- Investment: make users put something in so they return to check on it.
- Notifications opt-in only, triggered by user context.

---

### 100 Things Every Designer Needs to Know About People — Susan Weinschenk
> Design for the brain, not the screen.

- People scan, they don't read. Headers, bold key terms, short sentences.
- Faces draw attention instantly — they redirect where eyes go.
- People decide emotionally, justify rationally. Lead with the feeling.
- Errors cause stress. Friendly error messages reduce abandonment.
- Peak-end rule: users remember the peak + the end. Make the last step satisfying.

---

### Clean Code — applied to frontend
> Code is read far more than it's written.

- Component names describe what they render, not how.
- Hooks and functions do one thing.
- No magic numbers — use named constants or tokens.
- Dead code is deleted, not commented out.
- Nested JSX beyond 3–4 levels → extract a component.
- TypeScript types on all component props. No inline logic comments.

---

### Nielsen's 10 Heuristics — Applied

1. **Visibility of system status** — Always show loading, error, and success states.
2. **Match real world** — Use the user's language, not developer jargon.
3. **User control** — Destructive actions are confirmable or undoable.
4. **Consistency** — Same action looks the same everywhere.
5. **Error prevention** — Disable impossible actions. Validate inline.
6. **Recognition over recall** — Don't make users remember the previous screen.
7. **Flexibility** — Shortcuts for power users. Don't clutter the UI for the 95%.
8. **Aesthetic minimalism** — Every element competes for attention. Remove what doesn't earn its place.
9. **Help recover from errors** — Errors name the problem and suggest a fix, in plain language.
10. **Help and docs** — If a feature needs a help section, it's probably too complex.

---

## How to Prompt Dan's Mental Design Model

Dan doesn't use design software. He sees the layout in his head and describes it. Your job as a dev or AI agent:

1. **Translate, don't interpret.** If he says "the header should be sticky and white with a subtle border", implement exactly that — don't infer that he also wants a shadow or a different height.
2. **Ask about scope, not aesthetics.** He has the visual figured out. The questions worth asking are: which component owns this? what breakpoints does it affect? what else uses this?
3. **Propose with visuals.** When you need to make a design decision he didn't specify, describe it precisely: "I'll use `border-black/10` for the border — matches the pattern on the header. Let me know if you want something different."
4. **Screenshots are specs.** When he pastes a screenshot with a comment, that image IS the design brief. Study it, extract the constraints, implement.

---

## When Using AI Agents (Claude, Copilot, etc.)

### Model preference
Always use **Sonnet** (`model: "sonnet"`) when spawning sub-agents via the Agent tool. This applies to all projects unless explicitly overridden per-task.

### Good prompts
```
[WHAT] + [WHERE] + [HOW] + [CONSTRAINTS]

"Add a loading spinner [WHAT]
 to the submit button in src/features/auth/LoginForm.tsx [WHERE]
 that shows while isLoading is true [HOW]
 using the existing Button component's loading prop [CONSTRAINTS]"
```

- Specific file path included
- References existing design system components
- States the constraint or acceptance criteria

### Bad prompts
- `"Make the login page better"` — no spec, no scope
- `"Fix the button styles"` — which button? which file?
- `"Add a new styled button"` — always reference the existing system

### How to describe a visual change
| Instead of | Say |
|---|---|
| "Make it look better" | "Increase vertical spacing between form fields from 12px to 20px" |
| "The colors feel off" | "Background is white (#fff) but should be beige (#f0ede8) like all logged-in pages" |
| "Fix the mobile layout" | "On screens below 768px, stack the two columns vertically and hide the sidebar" |

---

## Webflow/Framer → Code Mental Model

| Webflow/Framer concept | Code equivalent |
|------------------------|-----------------|
| Component | React component (`<Button>`, `<Card>`) |
| Style override | className prop / Tailwind classes |
| Breakpoint | `sm:`, `md:`, `lg:` Tailwind prefixes |
| CMS collection | GraphQL query / database table |
| Interaction | CSS transition / Framer Motion |
| Symbol / master component | Shared component in `components/atoms/` |
| Page | Route + page component |
| Global styles | Tailwind config / CSS variables |
| Variable | Design token (CSS custom property) |
| Hover state | Tailwind `hover:` prefix |
| Condition visibility | Conditional rendering / `hidden` class |

---

## Designer → CLI Guide

This section is for designers transitioning from Figma/Framer/Webflow into the terminal + AI-agent workflow. The goal isn't to become a developer. The goal is to **stop being blocked by not having a dev** — to spin up prototypes, validate ideas, and ship design decisions independently.

---

### The Mental Shift

In Figma/Framer: you drag, click, and see results instantly.
In this workflow: you describe, and the agent builds. The tool is language, not a mouse.

The quality of what you get back = the quality of how you describe it.

This is not harder than design — it's just different. Your design vocabulary is your superpower here. You already know what things are called, what good looks like, and what's wrong. That's 80% of the skill.

---

### Track 1 — CLI + Vibe Coding (Junior Dev / QA)

**Goal:** Run dev servers, make small code changes with AI help, build throwaway prototypes to validate ideas before they go into production.

#### Terminal Basics (the only 10 commands you need)

```bash
# Navigate
ls                    # list files in current folder
cd folder-name        # go into a folder
cd ..                 # go up one level
pwd                   # show where you are right now

# Dev servers
npm run dev           # start the dev server (Fawnroad)
yarn start            # start the dev server (Finsera)
ctrl+C                # stop whatever is running

# Git basics
git status            # what changed?
git pull              # get latest from team

# When something breaks
rm -rf node_modules && npm install   # nuclear reset for dependencies
```

**Rule:** You don't need to understand everything. You need to recognize patterns. When you see an error in red, copy it and paste it to Claude. It knows what to do.

#### Vibe Coding Workflow

This is the loop for prototyping:

1. **Open Claude Code** in the project folder
2. **Load the skills:** `/soda-front` + the project's skill (`/soda-finsera`, `/soda-yardzen`, or `/soda-fawnroad`)
3. **Describe what you want** — use the prompt structure below
4. **Watch it build** — don't interrupt unless it's clearly going wrong
5. **Open the browser** — check `localhost:3000` (or whatever port — `/soda-help` has the list)
6. **Screenshot what's wrong** — paste into Claude, say "fix this"
7. **Repeat until it looks right**

You don't commit or push. Dan or another dev takes it from there.

#### How to Describe What You Want

```
"I want [WHAT] on [WHERE].
It should look like [REFERENCE or DESCRIPTION].
Use [COMPONENT or STYLE] if it exists.
Don't touch [WHAT TO LEAVE ALONE]."
```

**Examples:**

> "I want a card component on the home feed that shows a user avatar, their name, and a short bio. It should look like a Twitter/X profile card — minimal, no borders, just subtle shadow. Use the existing Card component. Don't touch the layout around it."

> "The spacing between the header and the first card feels too big. Reduce it by about half. Only change that gap, nothing else."

> "Add an empty state to this page. Use an emoji, a short title, and a button that says 'Get started'. Make it feel alive, not corporate."

#### What NOT to Ask the Agent to Do (as a prototype)

- Don't ask it to connect real data — use hardcoded dummy content for prototypes
- Don't ask it to add auth — skip it, just show the logged-in state
- Don't ask it to "make it production ready" — prototype first, polish later
- Don't ask it to change multiple screens at once — one component at a time

---

### Track 2 — Design Prompting (Designer)

**Goal:** Describe design decisions with enough precision that an AI agent (or a developer) can execute without asking follow-up questions.

The shift from Figma to prompting is this: instead of showing pixels, you describe intent.

#### The Precision Test

Before sending a prompt, ask yourself: if 3 different people read this, would they all build the same thing?

If no → add more specifics.

#### Prompt Formula

```
[COMPONENT or SCREEN] should [DO WHAT / LOOK LIKE WHAT].
[SPECIFIC visual detail: color, spacing, size, alignment].
[What it should feel like — emotional/brand tone].
[What to avoid].
[Reference — a product, a pattern, a screenshot].
```

**Weak prompt:**
> "The button should look better."

**Strong prompt:**
> "The primary CTA button should feel more confident. Increase the padding so it's wider — more Wise-style, less Bootstrap. Keep the existing color. The text should be slightly larger, not uppercase. It should feel like it deserves to be clicked."

**Weak prompt:**
> "The empty state looks sad."

**Strong prompt:**
> "The empty state needs to feel alive. Add a large emoji (pick something relevant to groups, like 👥 or ✨). Title in bold, one line max, friendly tone. A short subtitle — one sentence, lowercase, muted color. A primary CTA button below. The whole thing should feel like Duolingo — encouraging, not apologetic."

#### The 5 Things Designers Know That Make Prompts Better

1. **Name the component** — "the card", "the nav", "the input field" not "that thing"
2. **Name the state** — "on hover", "when loading", "when empty", "on mobile"
3. **Reference something real** — "like Wise", "like the card on the home page", "like the existing Button component"
4. **Specify what to leave alone** — "don't change the desktop layout, only mobile"
5. **Describe the feeling, not just the pixels** — "feels corporate → make it warmer" is a valid design note

#### Common Design Decisions → How to Prompt Them

| You notice | You say |
|---|---|
| Too much whitespace | "Reduce the vertical gap between X and Y by about half" |
| Color feels off | "The background should match the beige (#f0ede8) used on all other logged-in pages" |
| Text hierarchy broken | "The title should be bigger/bolder than the subtitle. Make the hierarchy more obvious" |
| Component looks inconsistent | "This button doesn't match the style of the other buttons on this page — align it" |
| Mobile layout broken | "On screens below 768px, stack these two columns vertically instead of side by side" |
| Animation feels wrong | "Remove the animation — it's distracting. Just show the content immediately" |
| Border looks too heavy | "Change the border to 1px, subtle — like `border-black/10`, not a solid black line" |

#### First Week Goals (Designer)

1. Load `/soda-front` in a Claude Code session and read through it
2. Pick one existing screen across any project and write a prompt to improve one thing
3. Share the prompt in the team channel — Dan gives feedback
4. Repeat until prompts get executed without clarifying questions

---

## QA Guide (Junior Dev)

This section is for the junior dev coming from Webflow/Framer. Your job is to be the last line of defense before anything ships. You don't need to write code — you need to verify it works exactly as intended and report back clearly.

---

### How to Think About QA

QA is not "click around and see if it breaks." It is structured verification against a spec. Your output is a clear pass/fail report that Dan or another dev can act on immediately.

The best QA testers ask: *"What was this supposed to do?"* — then verify it does exactly that, and nothing else broke in the process.

---

### How to Request a QA Testing Plan

When Dan ships a feature, ask for (or generate) a testing plan using this structure:

```
## QA Plan: [Feature Name]

### What was built
[1–2 sentences describing the feature]

### Where to test it
- URL / route: [e.g., localhost:3000/onboarding]
- Breakpoints to check: [Desktop / Tablet / Mobile]
- Auth state: [logged in / logged out / both]

### Test cases
| # | Action | Expected result | Pass/Fail |
|---|--------|-----------------|-----------|
| 1 | Click the submit button with empty form | Error message appears below each required field | |
| 2 | Click the submit button with valid data | Success state shown, redirect to /dashboard | |
| 3 | Resize to 375px width | Layout stacks vertically, no overflow | |

### Edge cases to check
- [ ] What happens with a slow connection (throttle in DevTools)?
- [ ] What if the user double-clicks the submit button?
- [ ] Does it work on Safari as well as Chrome?

### Regression check
- [ ] The rest of the page still loads correctly
- [ ] Other routes nearby still work
- [ ] No new console errors in DevTools
```

---

### Visual QA Checklist

Run this on every feature before marking it done:

**Layout**
- [ ] No elements overflowing their container
- [ ] No unexpected horizontal scroll
- [ ] Sticky header stays visible when scrolling
- [ ] Content is not cut off at any breakpoint

**Typography**
- [ ] No accidental uppercase or monospace fonts
- [ ] Text is readable (sufficient contrast against background)
- [ ] No text overflows its container

**Buttons & interactions**
- [ ] Every button does something — nothing is dead
- [ ] Hover states are visible
- [ ] Loading states appear when actions are processing
- [ ] Error states appear when something fails
- [ ] Success states appear when something works

**Borders & colors**
- [ ] No 2px borders anywhere
- [ ] No solid black borders on cards or containers
- [ ] Correct background color for logged-in pages (beige `#f0ede8` on Fawnroad)
- [ ] Brand colors match the design — nothing improvised

**Mobile / responsive**
- [ ] Test at: 375px (iPhone SE), 768px (tablet), 1280px (desktop)
- [ ] Touch targets are large enough to tap
- [ ] Desktop layout is unchanged (critical — never touch desktop when fixing mobile)

**Console**
- [ ] No red errors in the browser DevTools console
- [ ] No broken network requests (red lines in the Network tab)

---

### How to Write a Bug Report

When you find a bug, write it up clearly so it can be fixed without back-and-forth:

```
**Bug:** [Short name, e.g., "Submit button stays disabled after valid input"]

**Where:** [URL + breakpoint, e.g., localhost:3000/signup on mobile 375px]

**Steps to reproduce:**
1. Open the signup page
2. Fill in name and email
3. Leave password empty
4. Fill in password
5. Button remains disabled

**Expected:** Button becomes active after all fields are filled
**Actual:** Button stays disabled even with all fields valid

**Screenshot:** [paste screenshot]
```

---

### How to Use Webflow/Framer Knowledge in QA

Your background in visual tools is an asset. You know what things are *supposed* to look like. Use that:

- **Compare to reference:** If Dan showed a screenshot as the spec, compare the live UI pixel-by-pixel to that screenshot
- **Spot inconsistency:** If one card has rounded corners and another doesn't, that's a bug
- **Check spacing:** If something feels cramped or too loose compared to the rest of the page, flag it
- **Interaction feel:** If a hover state feels laggy or a transition looks jarring, that's worth noting

When in doubt: if something *feels* off, it probably is. Flag it.

---

### Communication Template (Reporting Back to Dan)

```
## QA Report: [Feature Name] — [date]

**Overall:** ✅ Pass / ❌ Fail / ⚠️ Pass with notes

**Bugs found:**
- [Bug 1 — see report above]
- [Bug 2]

**Looks good:**
- Desktop layout correct
- Mobile stacks properly
- Loading and error states work

**Notes:**
- [Anything that felt off but wasn't technically broken]
```

---

## Screenshot QA — Use `/screens`

> **The Screenshot QA pattern is its own skill: `/screens`** (`screens.md` in this repo — installed by `setup.sh`). **Whenever the user asks to take screenshots, QA a UI change visually, or capture routes for review, load `/screens` and follow it** — usage: `/screens <app> [routes...]` (e.g. `/screens build-marketplace / /packages`).

**Output convention:** `~/Desktop/screens/<app>/desktop/` and `~/Desktop/screens/<app>/mobile/` — one folder per viewport, one PNG per route, then `open` both folders.

**Viewports are fixed:** desktop **1280×800**, mobile **390×844**, tablet **768×1024** — same numbers as the Visual QA Checklist. Don't improvise sizes.

**Dev server ports per app:**

| Project / app | Port | Dev command |
|---|---|---|
| Yardzen `build-marketplace` | 4200 | `npx nx serve build-marketplace` (monorepo root) |
| Yardzen design-sandbox apps | 5173 | `npm run dev` (from the app folder) |
| Yardzen back-office | 4210 | `npx nx serve back-office` |
| Finsera dashboard | 3000 | `yarn start` |
| Finsera thematic-baskets | 3002 | `yarn start` |
| Fawnroad | 8888 | `npm run dev:start` (from `apps/web`) |

**Look at every screenshot before sharing.** A blank frame means the page didn't load — that's a failure, not a deliverable.

---

## Project-Specific Guides — load the project's skill

The per-project guides that used to live in this file are now their own skills. Load the one for the repo you're working in:

| Project | Skill | Covers |
|---|---|---|
| **Finsera** | `/soda-finsera` | Turborepo + MUI 7 stack, `@local/finsera-core`, theme system, thematic-baskets architecture, PostHog, GitLab workflow, Node 20.19.x |
| **Yardzen** | `/soda-yardzen` | NX monorepo + Next.js 15, Contentful, GraphQL codegen, design sandbox + back-office deploys, `@yz-ds` assets, yardzen-shop Typography rules |
| **Fawnroad** | `/soda-fawnroad` | React 19 + Vite + Wouter + Hono stack, design system + `fr-*` classes, magic-link auth, GraphQL-only data layer, UX Testing Bible, active flows |
| **Learn Land** | `/soda-learnland` | Jorge's AI video editor: scope, 2-week timeline (1–15 Dec 2026), flow-mapping process, ClickUp structure, open questions for Jorge |

If the skill isn't installed on this machine, run `bash ~/projects/soda/skills/setup.sh` (see Setup section at the top).
