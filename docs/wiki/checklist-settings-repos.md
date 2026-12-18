# Checklist: settings de repos (admin)

Aplicar en cada repo del flujo merge = release. Sin esto, el check de título del PR **no alcanza**.

## Merge methods

- [ ] **Allow squash merging**: ON
- [ ] **Allow merge commits**: OFF
- [ ] **Allow rebase merging**: OFF
- [ ] Default: **Squash and merge**
- [ ] Squash commit title: **Pull request title** (`PR_TITLE`) — no `COMMIT_OR_PR_TITLE`
- [ ] Squash commit message: a elección (`PR_BODY` o vacío); semantic-release solo usa la **primera línea** (el título)

## Branch protection (`master`)

- [ ] Require a pull request before merging
- [ ] Required approvals: **1**
- [ ] Require review from Code Owners: pendiente de revisión con el equipo (hoy suele estar ON)
- [ ] Require status checks to pass:
  - [ ] `PR title` / `title` (workflow `pr-title`)
  - [ ] `build` / `build / build` (en `api` hoy falta; en `app` ya está)
- [ ] Require branches to be up to date: ON (si ya está, dejarlo)

## Proceso (no es setting, es acuerdo)

- [ ] El **creador del PR** hace el squash merge
- [ ] Título del PR en conventional commits
- [ ] Aviso a soporte el día anterior al deploy

## Repos

| Repo | Squash only + PR_TITLE | 1 approve | Check `pr-title` | Check `build` |
|------|------------------------|-----------|------------------|---------------|
| `api` | [ ] | [ ] | [ ] (PR workflows) | [ ] |
| `app` | [ ] | [ ] | [ ] (PR workflows) | ya existe |
| `plex` | [ ] | (hoy 1) | ya existe | — |
| `log` | [ ] | [ ] | ya existe | — |
| `andes-font-icon` | [ ] | [ ] | ya existe | — |
