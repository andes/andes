# ADR 0001: Merge a master = release

- **Estado:** Accepted
- **Fecha:** 2026-12-18
- **Decisores:** Equipo de desarrollo ANDES

## Context

Los releases de `api` y `app` corrían por cron semanal (miércoles). Muchos títulos de PR no seguían conventional commits, así que semantic-release a veces no publicaba aunque hubiera cambios mergeados. La revisión concentraba merges y approves en pocas personas (2 approves + CODEOWNERS amplio), con lead times de semanas. Faltaba accountability: un release juntaba varios autores y no quedaba claro el dueño de cada cambio en producción.

## Decision

1. **Merge a `master` = release.** Cada merge que aporte un conventional commit (`feat` / `fix` / breaking) genera tag, GitHub Release e imagen Docker (o publicación npm en librerías). El deploy a producción sigue en **días definidos por el equipo**; no es automático con el merge.
2. **Solo Squash and merge.** Merge commit y Rebase merge deshabilitados. El squash usa el **título del PR** (`PR_TITLE`) como mensaje — no el commit de la rama.
3. **Títulos de PR con conventional commits.** Formato: `<tipo>(<módulo>): <asunto>`. Tipos: `feat`, `fix`, `perf`, `refactor`, `chore`, `docs`, `style`, `test`, `build`, `ci`, `revert`.
4. **1 approve** requerido. El **creador del PR es responsable de mergearlo** (squash) cuando CI + approve estén verdes.
5. **Checks obligatorios:** `pr-title` y `build` (en `api` y `app`). CODEOWNERS se revisa con el equipo (alcance por rutas críticas).
6. **US terminada** cuando el cambio está en producción y no fue rollbackeado.
7. **Soporte:** el día anterior al deploy se envía al equipo de soporte la lista de cambios que entran.
8. **ADRs** viven en este repo (`docs/adr/`). Los PRs incluyen o linkean ADR cuando el cambio lo requiere.

## Consequences

- Positivas: cada versión tiene un autor claro; releases no se traban por cron + títulos inválidos; menos burocracia de revisión.
- Negativas / trade-offs: hace falta disciplina en títulos; un merge malo sale como release (mitigado con CI, 1 review y rollback por tag de imagen).
- Follow-ups: días de deploy a definir; revisión de CODEOWNERS; hooks locales (commitlint) documentados en la wiki; extender el mismo patrón a paquetes npm (`plex`, `log`, `andes-font-icon`).
