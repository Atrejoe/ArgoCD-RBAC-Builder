# ArgoCD RBAC Builder

A standalone, dependency-free web GUI for composing [ArgoCD RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/) configuration.

Open `index.html` in any browser — no build step, no server, no dependencies.

## Features

- **Roles & grants builder** — each grant maps to a `p` policy line, with resource-aware action pickers (`logs` → `get`, `exec` → `create`, `extensions` → `invoke`, etc.) and object-pattern hints (`project/name` for app-scoped resources, name glob for the rest)
- **Allow / deny** toggle per grant
- **Bindings** — map SSO groups or local users to roles (`g` lines)
- **Global settings** — `policy.default`, `scopes`, `policy.matchMode`
- **Live, syntax-highlighted output** in three flavors:
  - `policy.csv`
  - full `argocd-rbac-cm` ConfigMap YAML
  - `kubectl patch` one-liner + `argocd admin settings rbac can` verification snippet
- Copy & download buttons, starter presets (read-only org, dev team per project, CI deployer)

## Usage

```bash
# after composing your policy, apply it:
kubectl apply -f argocd-rbac-cm.yaml -n argocd
```

Or serve it anywhere static files go (GitHub Pages works out of the box since the entry point is `index.html`).
