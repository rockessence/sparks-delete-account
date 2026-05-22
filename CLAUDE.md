# CLAUDE.md — sparks-delete-account

## Project overview

This repository hosts a minimal **static HTML micro-site** for the [Sparks](https://sparksapp.cz) mobile app. It serves two legal/support pages required by app-store guidelines (account deletion and privacy policy). There is no build step, no JavaScript framework, and no backend — pages are served directly as plain HTML files.

**Language:** All user-facing content is written in **Czech** (cs). Maintain this when editing copy.

---

## Repository structure

```
sparks-delete-account/
├── index.html      # Account-deletion instructions (Smazání účtu)
├── privacy.html    # Privacy policy / GDPR notice (Ochrana osobních údajů)
└── README.md       # Minimal placeholder
```

No build artefacts, no `node_modules`, no config files.

---

## Pages

### `index.html` — Account deletion page
- Explains to users how to delete their Sparks account from within the app (Settings → Account → Delete account).
- Must remain accurate any time the in-app deletion flow changes.
- Contact email: `support@sparksapp.cz`

### `privacy.html` — Privacy policy
- GDPR-compliant policy covering data controller identity, data categories, purposes, processors (Supabase), and user rights.
- **Last updated:** 28. 3. 2026 — update this date whenever content changes.
- Data processor: **Supabase Inc.** (EU-region database with encryption and Row-Level Security).
- Contact email: `info@sparksapp.cz`
- No third-party cookies, no advertising trackers.

---

## Styling conventions

- Inline `<style>` blocks only — no external CSS files or frameworks.
- `body` uses `font-family: sans-serif`, `max-width` centered layout (`600px` on index, `680px` on privacy), `margin: 60px auto`, `padding: 0 20px`, `color: #333`.
- Keep styles minimal and consistent with the existing pattern. Do not introduce utility-class frameworks (Tailwind, Bootstrap, etc.).

---

## Development workflow

There is no local dev server or build process. To preview changes, open the HTML file directly in a browser or use any simple static server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

No linting, no tests, no CI pipeline is configured.

---

## Git conventions

- Branch for ongoing AI-assisted work: `claude/claude-md-docs-FYZ8O`
- Default branch: `main`
- Commit messages are short and descriptive (e.g. `privacy.html`, `index.html`).
- Push with: `git push -u origin <branch-name>`

---

## Key constraints

- **No JavaScript** — keep the pages purely HTML/CSS.
- **Czech copy only** — do not translate or add English copy to user-facing pages.
- **GDPR accuracy** — any change to data handling must be reflected in `privacy.html` with an updated "Poslední aktualizace" date.
- **Minimal footprint** — do not add build tools, package managers, or external dependencies.
