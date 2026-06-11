# CLAUDE.md

## Project

Standalone web GUI for generating ArgoCD RBAC config (`policy.csv` / `argocd-rbac-cm` ConfigMap).

## Architecture

- **Single file**: `index.html` — vanilla HTML/CSS/JS, zero dependencies, no build step. Keep it that way unless explicitly asked otherwise.
- State lives in a single `state = { roles, bindings }` object; `RESOURCES` maps each ArgoCD resource to its valid actions and whether objects are project-scoped (`<project>/<name>`) or name-globbed.
- `render()` rebuilds the form DOM; `renderOutput()` rebuilds only the output pane.
- **Focus-loss guard**: text inputs use `softRole/softGrant/softBinding` on `input` (state + output only) and full `render()` on `change`. Never call `render()` from a text input's `input` event — it destroys focus.
- Output generation: `buildCSV()`, `buildYAML()`, `buildPatch()`; highlighting via `hlCSV()` / `hlYAML()`.

## Conventions

- Design tokens are CSS custom properties in `:root` (ArgoCD-orange accent, teal/violet/gold token colors mirrored in the output legend).
- Validate actions against ArgoCD docs before adding (e.g. fine-grained `update/*`, `delete/*` on applications).

## Ideas / backlog

- Import/parse an existing policy.csv back into the builder
- Fine-grained application sub-resource actions (`update/*/Deployment/...`)
- "Can subject X do Y?" simulator (port of `argocd admin settings rbac can`)
- localStorage persistence (note: fine here since it runs as a real static page)
