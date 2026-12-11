# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## Execution & Validation (Highest Priority)
1. **[2026-03-11] Repo starts empty — keep pages minimal until asked**
   Do instead: add only the page/route requested; no framework scaffolding unless Thomas asks.

## Domain Behavior Guardrails
1. **[2026-03-11] Portfolio is static HTML at repo root**
   Do instead: edit `index.html` for the listing; project pages live in `projets/<slug>/index.html`.
2. **[2026-03-11] Project assets live under assets/projects/<slug>/**
   Do instead: store each project logo as `assets/projects/<slug>/logo.png` (or jpg); never leave assets at repo root.

## User Directives
1. **[2026-03-11] Keep napkin out of git**
   Do instead: ignore `.claude/napkin.md` in `.gitignore`; never commit it.
2. **[2026-03-11] Projets listing: 4 equal cards, linked**
   Do instead: keep borderless cards in a 4-col grid; 3D + hover; cards link to `projets/<slug>/`.
3. **[2026-03-11] Project detail pages stay empty except top logo**
   Do instead: only a large centered logo at the top until Thomas asks for more content.
