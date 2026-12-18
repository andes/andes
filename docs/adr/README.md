# Architecture Decision Records (ADR)

Registro de decisiones de arquitectura y de proceso del ecosistema ANDES.

## Cuándo hace falta un ADR

Creá un ADR si el cambio:

- cambia el flujo de desarrollo, release o deploy;
- introduce o reemplaza una dependencia / servicio con impacto transversal;
- modifica un contrato público (API, eventos, paquetes npm);
- tiene trade-offs relevantes o es difícil de revertir.

No hace falta ADR para fixes, refactors locales ni features de un solo módulo sin impacto de plataforma.

## Cómo crear uno

1. Copiá `0000-plantilla.md` a `NNNN-titulo-corto.md` (siguiente número libre).
2. Completá Context, Decision, Consequences.
3. Abrí el PR en el repo afectado (`api`, `app`, etc.) y linkeá el ADR, **o** abrí el PR de ADR en este repo (`andes/andes`) y referencialo desde el PR de código.
4. Mergeado el ADR, queda como fuente de verdad. Si la decisión cambia, no borres el ADR: agregá uno nuevo que lo supersede.

## Índice

| ADR | Título | Estado |
|-----|--------|--------|
| [0001](0001-merge-equals-release.md) | Merge a master = release | Accepted |
