# Instructivo: hooks locales (commitlint)

Validación **local** del mensaje de commit, alineada al check de título del PR en GitHub. No reemplaza ese check: el merge es **siempre Squash and merge** y el mensaje que lee semantic-release es el **título del PR**.

## Qué valida

Primera línea del commit:

```
<tipo>(<módulo>): <asunto>
```

Tipos permitidos: `feat`, `fix`, `perf`, `refactor`, `chore`, `docs`, `style`, `test`, `build`, `ci`, `revert`.

El módulo (scope) es opcional. Ejemplos válidos:

- `feat(AM): escanear QR de los nuevos DNI`
- `fix(HUDS): restaurar descarga de CDAs históricos`
- `chore: activar check de título de PR`

## Instalación (por repo)

Cuando el repo tenga husky + commitlint (ver `package.json` y carpeta `.husky/`):

```bash
npm install
# husky deja el hook commit-msg apuntando a commitlint
```

Si el hook no corre:

```bash
npx husky install
```

## Flujo recomendado

1. Commits en la rama: podés usar conventional commits locales (el hook te avisa).
2. Al abrir el PR, el **título** tiene que ser conventional: es lo que queda en `master` tras el squash.
3. El check **PR title** en CI tiene que estar verde para poder mergear.
4. Mergeás con **Squash and merge**.

## Si necesitás saltear el hook (caso excepcional)

```bash
git commit --no-verify -m "mensaje"
```

Usarlo solo en emergencias. El PR igual tiene que pasar el check de título en GitHub.

## Relación con el release

| Pieza | Rol |
|-------|-----|
| Hook local (`commit-msg`) | Feedback temprano al desarrollar |
| Check `pr-title` en CI | Gate obligatorio del PR |
| Squash and merge + título del PR (`PR_TITLE`) | Único mensaje que llega a `master` |
| semantic-release | Lee ese mensaje y publica (o no) |

Ver también: [Guía para GIT](guia-para-git.md), [checklist de settings](checklist-settings-repos.md) y [ADR 0001](../adr/0001-merge-equals-release.md).
