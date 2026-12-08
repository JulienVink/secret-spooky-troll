# Copilot instructions for Eco-growth Discovery

## Project overview
- This repository is a lightweight Microsoft Office add-in for PowerPoint, not a full web app or backend service.
- Keep changes in the static add-in flow: `index.html`, `index.css`, `index.js`, and `manifest.xml`.
- Prefer simple vanilla JavaScript and DOM updates over frameworks, build tooling, or new dependencies.

## Architecture and file usage
- `index.html` defines the task-pane markup and loads Office.js plus the local script.
- `index.js` should continue to initialize through `Office.onReady(...)` and support the PowerPoint host or a browser fallback when `info.host` is unavailable.
- `index.css` holds styling; avoid inline styles or embedded `<style>` blocks.
- `manifest.xml` is the Office add-in manifest; change it only when app metadata, permissions, or the source URL truly change.
- `README.md` should stay aligned with setup and usage changes.

## Runtime and validation
- Run the app locally with `npm start`, which serves the add-in on `http://localhost:3000`.
- For validation, use `npm test` as the baseline smoke check. This repository does not currently contain automated unit/integration tests.
- When changing behavior, verify the UI still initializes correctly in the Office task pane or at minimum via the local browser preview path.

## Security and add-in constraints
- Preserve the restrictive CSP in `index.html`: allow only `self` and `https://appsforoffice.microsoft.com` for scripts, and keep styles restricted to `self`.
- Do not introduce unsafe inline script or style patterns.
- Keep the add-in client-side only unless a backend requirement is explicitly requested and approved.

## Contribution expectations
- Keep diffs small, targeted, and consistent with the existing project style.
- Preserve the existing “Eco-growth Discovery” branding and the default initials behavior unless the task explicitly says otherwise.
- When dependency or security fixes are required, keep them isolated from unrelated product changes and update lockfiles consistently.
- Do not add unrelated frameworks, tooling, or architecture churn to a simple static Office add-in.
