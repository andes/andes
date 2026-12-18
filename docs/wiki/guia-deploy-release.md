# Pasos para realizar un deploy desde un release específico

> **Nota (2026-12):** el merge a `master` es siempre **Squash and merge** y genera el release (tag + imagen) automáticamente. El **deploy a producción** sigue siendo en días definidos por el equipo. El día anterior al deploy se avisa a soporte con los cambios que entran. Ver [Guía para GIT](guia-para-git.md) y [ADR 0001](../adr/0001-merge-equals-release.md).

## Step by Step

1. **Revisión**: Revisar el release de API y APP a deployar en [API](https://github.com/andes/api/releases) y [APP](https://github.com/andes/app/releases).
2. **Selección**: Elegir la versión (ej. 5.0.9).
3. **Deploy**: En el servidor, en app y api:
   - `git fetch`
   - `git checkout v5.9.0` (ejemplo)
   - `npm i` y `npm start` (api)
   - `npm i` y `npm run build` (app)
4. **Verificación**: app sin errores de deps; `config.private`; api estable en PM2; bases operativas.
