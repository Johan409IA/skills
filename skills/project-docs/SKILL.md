---
name: "project-docs"
description: 'Create or update a project''s documentation set — README.md, AGENTS.md, MEMORY.md, roadmap.md, CHANGELOG.md, DESIGN.md, docs/prd.md, docs/architecture.md, docs/plans/, and API docs (OpenAPI + Scalar). Use this whenever the user asks to "document my project", "documenta mi proyecto", "crea/actualiza el AGENTS.md o MEMORY.md", "crea/actualiza el PRD o el roadmap", "genera el README", "actualiza el CHANGELOG", "crea/actualiza el DESIGN.md", "documenta el diseño visual", "escribe el architecture.md", or mentions keeping agent instructions/memory/plans in sync after finishing work — even if they only name one file, since these docs are interdependent and should be checked together.'
---

# Project Docs

Helps create and keep up to date the full documentation set of a software project, following a fixed structure and a fixed relationship between `AGENTS.md` and `MEMORY.md`. Use this any time the user wants documentation generated from scratch, refreshed after changes, or kept consistent across files.

## Target structure

Every project this skill manages should converge toward this layout:

```
mi-proyecto/
├── README.md          # qué es, cómo levantarlo
├── AGENTS.md           # reglas e instrucciones para agentes
├── MEMORY.md            # decisiones vigentes y lo descartado
├── roadmap.md            # fases y su estado: en qué orden se construye
├── CHANGELOG.md          # qué cambió entre versiones
├── DESIGN.md             # sistema de diseño visual (solo si hay UI)
└── docs/
    ├── prd.md             # qué se construye: problema, funcionalidades, reglas de negocio
    ├── architecture.md
    ├── plans/            # planes de los agentes, uno por archivo
    └── (OpenAPI + Scalar servido desde la API en /docs)
```

If the project already has some of these files, read them first and update in place — don't blindly overwrite. If a file is missing, create it following the matching template below.

## Workflow

1. **Survey what exists.** List the project root and `docs/` to see which files are already there. Read any existing `AGENTS.md`/`MEMORY.md`/`CHANGELOG.md`/`README.md`/`roadmap.md`/`docs/prd.md`/`docs/architecture.md` in full — they're short by design.
2. **Figure out scope.** If the user names a specific file ("actualiza el CHANGELOG"), focus there, but still check whether that change should ripple into `MEMORY.md` or `AGENTS.md` (see the propagation rule below). If the user says something general like "documenta mi proyecto" or "actualiza la documentación", go through every file in the structure above.
3. **Gather the facts** you need from the codebase itself (package manifests, entry points, scripts, routes, recent commits) rather than guessing. Don't invent commands, stack details, or endpoints — verify them by reading the code or config files.
4. **Write or update each file** using the matching reference template. Keep the strict length limits on `AGENTS.md` (~30-40 lines) and `MEMORY.md` (~50 lines) — these are load-bearing constraints, not suggestions, because agents re-read these files every session and bloated versions stop being useful.
5. **Report back** which files were created vs. updated, and flag anything you couldn't verify (e.g. "no encontré un comando de test, confirmalo").

## The documents

### README.md

Answers "what is this and how do I run it" for a human. See `references/readme-template.md`. Pull the run/install/test commands straight from the project's actual scripts (`package.json`, `Makefile`, `pyproject.toml`, etc.) — never guess at command names.

### AGENTS.md

Instructions for coding agents working in this repo. See `references/agents-template.md` for the exact sections and ordering. Hard limit: ~30-40 lines total. If it's already longer, your job when updating it is as much about _trimming_ as adding — move anything that reads like a transient decision or an in-progress note into `MEMORY.md` instead, and keep only durable rules here.

In the template's "Reglas de dominio / trampas conocidas" section, write only the 2-3 business rules that are easy to break when programming, one line each. Do not add pointers to `docs/prd.md` or `roadmap.md` to `AGENTS.md`: its only reference to project docs stays the one to `MEMORY.md` in the "Memoria" section. If the project has no defined business rules yet, keep the section minimal and don't invent rules.

### MEMORY.md

Session-to-session memory: what's true right now, why key decisions were made, what was tried and rejected, what's next. See `references/memory-template.md`. Hard limit: ~50 lines. When updating, actively prune — delete or compress entries that no longer matter rather than letting the file grow forever.

**How AGENTS.md and MEMORY.md relate** (this is the core convention — get it right):

- `AGENTS.md` must contain a short "Memoria" section telling agents to read `MEMORY.md` at the start of a task and update it at the end. Use this exact wording as a base, adapting only if the project already phrases it differently:
  ```markdown
  ## Memoria

  - Al empezar, lee `MEMORY.md` para conocer el estado del proyecto y las decisiones tomadas.
  - Al terminar una tarea, actualízalo: estado actual, decisiones importantes (con su porqué) y errores a evitar.
  - Mantenlo breve (máximo ~50 líneas): resume o elimina lo que ya no aporte.
  - Si algo se convierte en una regla permanente, propón moverlo a `AGENTS.md` en lugar de dejarlo en la memoria.
  - No guardes nunca datos sensibles (claves, tokens, datos personales).
  ```
- `AGENTS.md`'s "Límites" section must include `✅ Siempre: actualizar MEMORY.md al terminar cada tarea.`
- **Propagation rule**: `MEMORY.md` holds things that are true _for now_ — current state, decisions with their reasoning, lessons learned, next steps. `AGENTS.md` holds things that are true _always_ — permanent rules, conventions, stack, limits. When something in `MEMORY.md` stops being a one-off decision and becomes a standing rule (e.g. "we decided to never use X" turns into "never use X, period"), move it up into `AGENTS.md` and remove it from `MEMORY.md`. When updating either file, always check whether this promotion should happen.
- Never write secrets, tokens, or personal data into either file.

### Where each kind of information lives

The five context docs split the information so that each fact has exactly one home:

| Doc                    | Answers                                         | Kind of information                                 |
| ---------------------- | ----------------------------------------------- | --------------------------------------------------- |
| `AGENTS.md`            | ¿Cómo se trabaja aquí?                          | Permanent: rules, commands, conventions, limits     |
| `MEMORY.md`            | ¿Qué es verdad ahora y por qué?                 | Temporary: state, decisions with their why, lessons |
| `docs/architecture.md` | ¿Cómo está construido?                          | Structural: components, flow, design decisions      |
| `docs/prd.md`          | ¿Qué se construye y qué reglas del negocio hay? | Definition: problem, features, business rules       |
| `roadmap.md`           | ¿En qué orden y cuándo se cierra cada fase?     | Plan: phases, tasks, closure criteria               |

Before writing a fact into a doc, check it doesn't already live in another one, and don't duplicate it. The only business rules that appear in `AGENTS.md` are the 2-3 easy-to-break ones described above.

### docs/prd.md

Answers "what is being built and which business rules apply." It is the definition doc: it never contains tech stack, folder structure, commands, conventions, project state, phases or acceptance criteria (those live in `docs/architecture.md`, `AGENTS.md`, `MEMORY.md` and `roadmap.md`). See `references/prd-template.md` for the 6-section template (~30-60 lines). Take its content from what the user has described or decided (including any interview or decisions document they have) — distill it, don't copy it, and never invent features or rules.

Rules:

- **Funcionalidades** are one line each with a stable ID (`F-XX`). No priority or phase columns: the roadmap orders them and references them by ID.
- **Fuera de alcance** is the counterpart of the features list; there is no "Incluye" section.
- **Reglas de negocio** only holds what can't be deduced from the code. There is no glossary section: ambiguous terms go in one line there.
- **Pendientes** only holds what is still open. When one is resolved, turn it into a business rule or a decision in `MEMORY.md` and delete it here.
- The PRD never mentions phases or status. Only `roadmap.md` points to the PRD, by ID.
- Never mention agents, skills, tools or review steps in the PRD.

### roadmap.md

Answers "in what order is it built and when is each phase closed." It lives at the **project root**. See `references/roadmap-template.md` for the template.

Rules:

- **Phase 0 is foundations** (scaffold, environment, linter, base tests) and is the only phase without a usable result.
- **Every other phase is a vertical slice**: its `Resultado funcional` is written in first person and must be something the user can run and try. If it reads "tengo el módulo X", the phase is cut by layer: re-slice it. Tasks go through every layer the result needs.
- **Only three blocks per phase**: `Resultado funcional`, `Tareas`, `Criterios de cierre`. No risks, objective, per-phase out-of-scope or "Hecho cuando" blocks, to keep the file light.
- **Closure criteria** are only the conditions the phase must meet to be closed. In Phase 0, the first criterion verifies the bootstrap path with exact, project-verified commands (set up, run checks, and start the app as applicable); it is not a product-feature flow. In every later phase, the first criterion is the user's end-to-end functional flow with exact steps. Generic rules (lint, tests, build) live once in `Reglas de cierre` and are not repeated per phase.
- **Detail only where it's needed**: when creating the initial roadmap, Phase 0 is the active phase and gets full tasks and closure criteria; all later phases get one line each with their name and functional result. When a phase closes, compress it to one or two lines and fully detail the next active phase.
- **Markable**: tasks and criteria use `[ ]`/`[x]`. A phase's `Estado` becomes ✅ when all its criteria and the `Reglas de cierre` are met.
- `Entrega` references the PRD's `F-XX` IDs. The roadmap is the only place where phase state and the feature-to-phase mapping live; don't duplicate phase status in `MEMORY.md`.
- Define the phases yourself, as vertical slices, from the PRD's features and `docs/architecture.md`. Don't ask for confirmation and don't flag them as proposals. Stop and ask only when a decision truly can't be derived from the PRD and the architecture (an unforeseen decision).
- Never write steps about reviews, QA, agents, skills or tools in the roadmap: how the work is reviewed is the user's decision.
- Keep it light: ~60-100 lines.

### CHANGELOG.md

Answers "what changed between versions." Follow the [Keep a Changelog](https://keepachangelog.com) convention (`Added`/`Changed`/`Fixed`/`Removed` under each version, newest on top, with an `Unreleased` section at the top for work in progress). See `references/changelog-template.md`. When updating, add entries under `Unreleased` as work happens, and only cut a new dated version section when the user indicates a release.

### DESIGN.md

Answers "what does it look like and how should the UI be built" — the visual design system, read by agents that generate UI. It lives at the **project root** (not in `docs/`), next to `AGENTS.md`. It follows the open [Google Stitch DESIGN.md format](https://stitch.withgoogle.com/docs/design-md/overview/) (spec: github.com/google-labs-code/design.md, currently `alpha`). See `references/design-template.md` for the template and an explanation of each block.

- **Only for projects with a user interface** (web, mobile, desktop). If the project is a pure API/CLI/library with no UI, don't create it and say so in the report.
- **Two layers**: YAML frontmatter with machine-readable tokens (`colors`, `typography`, `rounded`, `spacing`, `components`) — these are the normative values — plus a markdown body that explains the _why_. Tokens say _what_; prose says _when and why_ and refers to tokens by name instead of repeating hex codes.
- **Section order is fixed**: Overview → Colors → Typography → Layout → Elevation & Depth → Shapes → Components → Do's and Don'ts. Keep these headings in English exactly as written (tools match them by name; the aliases `Brand & Style`, `Layout & Spacing` and `Elevation` are also accepted) and write the prose in the project's language. Sections can be omitted but not reordered, and a duplicated heading is an error. Extra sections (e.g. Iconography & Imagery, Motion, Accessibility) are allowed — always place them after Do's and Don'ts.
- **Take values from the code, never invent them**: Tailwind config, CSS variables (`:root`, `globals.css`), UI-library theme files, loaded fonts, Figma/DTCG token exports. If the project has a UI but no defined visual identity yet, propose values and flag them in the report as "propuesta, confirmar".
- If a `DESIGN.md` already exists, read it and update in place — never silently overwrite. Keep tokens in sync with the code when colors, fonts or spacing change.
- No strict line limit (it's a reference doc like `docs/architecture.md`), but keep each section focused: 3–6 bullets or a short paragraph.
- **Validate**: if Node is available, run `npx @google/design.md lint DESIGN.md` and fix errors (`broken-ref`) and reasonable warnings (`missing-primary`, `contrast-ratio`, `section-order`); otherwise tell the user the command.
- If `AGENTS.md` exists and doesn't mention `DESIGN.md`, suggest to the user (don't apply it on your own) adding a one-line pointer so UI agents read it before generating UI — mind the ~30-40 line limit of `AGENTS.md`.

### docs/architecture.md

Answers "how is this built" — components, data flow, key design decisions and why, notable constraints. See `references/architecture-template.md`. This is the one doc that can run longer than the others since it's a reference doc, not something re-read every session — but still favor diagrams and short sections over long prose. Use a mermaid diagram for the main component/data-flow view when it helps.

### docs/plans/

When an agent produces a plan for a non-trivial task (a multi-step implementation plan, a migration plan, a refactor plan), save it here as its own file instead of only leaving it in chat. Create the directory if it doesn't exist. Name files `YYYY-MM-DD-short-slug.md` (e.g. `2026-10-03-add-payment-webhook.md`) so they sort chronologically. Each plan file should be self-contained: goal, approach, steps, open questions. Don't delete old plans after they're done — they're a historical record; if the project wants a "done" marker, add a one-line status note at the top of the file instead of removing it.

### API docs — OpenAPI + Scalar

These are **not** a static markdown file — they're served live from the API, typically at a `/docs` or `/reference` route via [Scalar](https://scalar.com)'s API reference renderer reading an OpenAPI spec. When asked to set up or update API docs:

1. Check whether the project already generates an OpenAPI spec (framework decorators/annotations, a `openapi.yaml`/`openapi.json` file, or a spec-generation library already in dependencies).
2. If the spec exists but isn't served via Scalar yet, wire up the Scalar middleware/handler for the project's framework (Scalar has official integrations for most common backend frameworks — check current package names/APIs rather than assuming, since this ecosystem moves fast) and mount it at `/docs`.
3. If no spec exists yet, generate one from the existing routes/handlers (most frameworks have a library that derives OpenAPI from route definitions/types — prefer that over hand-writing YAML) before wiring up Scalar.
4. Never hand-maintain a giant static OpenAPI YAML by hand if the framework can derive it from code — that drifts out of sync immediately. Prefer code-first generation.
5. Note the `/docs` URL in `README.md` once it's set up, so humans know where to find it.

## Checklist before finishing

- [ ] `AGENTS.md` is ≤ ~40 lines and has a "Memoria" section pointing at `MEMORY.md`
- [ ] `AGENTS.md`'s "Reglas de dominio / trampas conocidas" holds only 2-3 rules that are easy to break when programming, and `AGENTS.md` has no pointers to `docs/prd.md` or `roadmap.md`
- [ ] `MEMORY.md` is ≤ ~50 lines and nothing permanent is stranded there that belongs in `AGENTS.md`
- [ ] `README.md` commands were verified against actual project config, not assumed
- [ ] `CHANGELOG.md` follows Keep a Changelog format with an `Unreleased` section
- [ ] `DESIGN.md` (only if the project has a UI) is at the project root, its tokens match the real code, sections follow the canonical order and `npx @google/design.md lint DESIGN.md` reports no errors
- [ ] `docs/architecture.md` reflects the current structure, not a stale one
- [ ] `docs/prd.md` has its six sections (~30-60 lines), no phases, status or tech details, and its `F-XX` IDs match those referenced in `roadmap.md`
- [ ] `roadmap.md` has the closure rules, the summary table and only the phase in progress in detail; every phase after 0 has a `Resultado funcional` the user can run; closed phases are compressed
- [ ] Neither `docs/prd.md` nor `roadmap.md` mentions agents, skills, tools or review/QA steps
- [ ] New agent plans are saved under `docs/plans/` with a dated filename
- [ ] Nothing sensitive (keys, tokens, personal data) was written into any doc
