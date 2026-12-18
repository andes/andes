# Guía para utilización de GIT

## Flujo actual: merge = release

En `api`, `app` y paquetes npm del ecosistema:

1. Abrís un PR contra `master`.
2. El título del PR sigue [conventional commits](#título-del-pr-conventional-commits).
3. CI en verde (`pr-title`, `build`, …) + **1 approve**.
4. **El creador del PR lo mergea con Squash and merge.** El título del PR es el único mensaje que queda en `master`.
5. Ese merge dispara **release** (tag + GitHub Release + imagen Docker o publish npm) cuando el tipo es `feat`, `fix` o hay breaking change.

### Merge: siempre Squash and merge

- **Solo** Squash and merge. Merge commit y Rebase merge quedan deshabilitados en los repos.
- El título del squash es el **título del PR** (setting `PR_TITLE`), no el mensaje del commit de la rama.
- Por eso el título del PR tiene que ser conventional: es lo que lee semantic-release.

**Merge = release ≠ deploy a producción.** El deploy a prod ocurre en **días que define el equipo de desarrollo**. El día anterior se avisa a soporte con los cambios que entran.

La User Story se considera terminada cuando el cambio está **en producción y no fue rollbackeado**.

Decisión documentada: [ADR 0001](https://github.com/andes/andes/blob/master/docs/adr/0001-merge-equals-release.md).  
Settings de admin: [checklist-settings-repos.md](checklist-settings-repos.md).

## Título del PR (conventional commits)

Con squash merge, **el título del PR es el único mensaje que lee semantic-release**. Tiene que ser:

```
<tipo>(<módulo>): <asunto>
```

El módulo (scope) es opcional.

### Tipo

| Tipo | Uso |
|------|-----|
| `feat` | Nueva funcionalidad → version minor |
| `fix` | Bug → version patch |
| `perf` | Performance |
| `refactor` | Refactor sin cambiar comportamiento |
| `docs` | Solo documentación |
| `style` | Formato / lint sin cambiar semántica |
| `test` | Solo tests |
| `chore` | Build, deps, tareas de mantenimiento |
| `build` / `ci` | Build system / CI |
| `revert` | Revertir un cambio |

`BREAKING CHANGE` en el cuerpo del commit/PR o `feat!:` / `fix!:` → version major.

### Módulo o Ámbito

Módulo afectado. Ejemplos: `AM`, `HUDS`, `REC`, `MPI`, `RUP`, `citas`, `package`.

Antes se usaba como prefijo libre (`AM - …`). Ahora va como scope: `feat(AM): …`.

### Asunto

- Corto, en imperativo (`agregar`, `corregir`, no `agregado` / `se corrigió`)
- Sin mayúscula inicial
- Sin punto final

### Ejemplos

```
feat(AM): escanear QR de los nuevos DNI
fix(HUDS): restaurar descarga de CDAs históricos
refactor(LAB): agregar parámetro nombre para gemelares
chore: activar check de título de PR
```

### Ejemplos a evitar

```
AM - Escanear qr de los nuevos DNI
Correcciones 27/11
fixed a bug
little fix
commitcito
update
```

## Pull request y merge

1. Título conventional (obligatorio; lo valida el check `pr-title`).
2. Completar el template del PR (requerimiento, ADR si aplica, tests, etc.).
3. Asignar revisor. Hace falta **1 approve**.
4. Esperar CI verde.
5. **Mergeá vos** con **Squash and merge**. Sos dueño del release que genera.

Si el cambio es de arquitectura o de proceso, linkeá o incluí un [ADR](https://github.com/andes/andes/tree/master/docs/adr).

## Deploy a producción

- Días de deploy: **a definir por el equipo de desarrollo**.
- El día anterior: enviar a soporte la lista de releases / PRs que entran.
- Ver también: [Guía deploy release](guia-deploy-release.md).

## ADRs

Viven en el repo [`andes/andes`](https://github.com/andes/andes/tree/master/docs/adr). Plantilla y criterios en el README de esa carpeta.

## Hooks locales

Feedback temprano al commitear. No reemplazan el check del PR. Instructivo: [Hooks locales](hooks-locales.md).

## Comandos frecuentes

### Actualización periódica con master

```
git pull --rebase origin master
```

### Estado actual

```
git status
```

### Manejo de ramas

```
git switch -c feature/mi-cambio
git switch master
```

### Operaciones especiales

Para traer un commit puntual de otra rama: `git cherry-pick <sha>`.

## Nociones generales

- Un PR = un cambio coherente (facilita release y rollback).
- El código tiene que compilar y pasar CI antes del merge.
- Preferí `refactor` (no `ref`) como tipo.
- Nunca uses Merge commit ni Rebase merge en estos repos.
