# docs/prd.md — plantilla

Responde "qué se construye y qué reglas del negocio hay". Es el documento de definición: no lleva stack, estructura de carpetas, comandos, convenciones, estado del proyecto, fases ni criterios de cierre (eso vive en `docs/architecture.md`, `AGENTS.md`, `MEMORY.md` y `roadmap.md`). Seis secciones, ~30-60 líneas.

```markdown
# PRD: [Nombre del proyecto]

## Problema

[Dos o tres frases: qué dolor resuelve y para quién.]

## Usuarios y permisos

- [Rol]: qué puede hacer
- [Rol]: qué puede hacer

## Funcionalidades

- F-01 [nombre]: qué hace, en una línea
- F-02 [nombre]: qué hace, en una línea

## Fuera de alcance

- [Lo que no se construye]

## Reglas de negocio

- RN-01: [cálculo, estado o restricción que no se deduce del código]
- Términos ambiguos: "[término]" = [definición en una línea]

## Pendientes

- ¿[Pregunta aún no resuelta]?
```

## Al adaptar la plantilla

- Registra solo preguntas todavía abiertas, sin fase, prioridad ni estado. Nunca las conviertas en funcionalidades confirmadas sin respaldo del usuario. Al resolver una pregunta, incorpora la respuesta a `Reglas de negocio` si es permanente, o a `MEMORY.md` si es una decisión vigente; luego elimina la pregunta.
- Mantén estables los `F-XX` al editar la lista: renumerarlos rompe las referencias de `roadmap.md`. Si una funcionalidad se descarta, no reutilices su ID para una distinta.
- Nunca agregues prioridad o fases para llenar huecos del PRD: la secuencia y el estado viven en `roadmap.md`.
