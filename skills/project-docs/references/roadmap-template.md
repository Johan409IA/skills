# roadmap.md — plantilla

Responde "en qué orden se construye y cuándo se cierra cada fase". Vive en la raíz del proyecto. Con una sola fase detallada y el resto comprimido, ocupa ~60-100 líneas.

```markdown
# Roadmap: [Nombre del proyecto]

> Fuente de verdad: docs/prd.md. Si se aprueba una decisión nueva, actualizar primero el PRD y luego este roadmap.

## Reglas de cierre (aplican a toda fase)

- Lint, typecheck, tests y build sin errores
- Lo entregado funciona de punta a punta
- No se tocó nada fuera del alcance de la fase
- Documentación al día

## Resumen de fases

| Fase | Nombre    | Estado | Entrega    | Resultado funcional                       |
| :--: | --------- | :----: | ---------- | ----------------------------------------- |
|  0   | Cimientos |   🔄   | —          | Preparación; todavía sin resultado usable |
|  1   | [nombre]  |   ⬜   | F-01, F-02 | Puedo [acción concreta del usuario]       |
|  2   | [nombre]  |   ⬜   | F-03       | Puedo [otra acción concreta del usuario]  |

## Fase 0 🔄 Cimientos

**Resultado funcional:** No aplica; esta fase prepara la base y no entrega una funcionalidad usable.

**Tareas**

- [ ] [Preparar el entorno y el scaffold definidos para el proyecto]
- [ ] [Configurar lint, typecheck y tests base que correspondan]

**Criterios de cierre**

- [ ] Bootstrap verificado de punta a punta: [comandos reales para preparar, ejecutar comprobaciones y arrancar la aplicación, según aplique]
- [ ] [Criterio adicional de cimientos, verificable]

## Fase 1 ⬜ [nombre] — Puedo [acción concreta del usuario]

## Fase 2 ⬜ [nombre] — Puedo [otra acción concreta del usuario]
```

## Al adaptar la plantilla

- Al crear el roadmap inicial, Fase 0 es la activa (`🔄`) y lleva las tareas y criterios detallados; las fases posteriores quedan en una línea con nombre y resultado funcional. No copies estados como si el ejemplo fuera un proyecto ya iniciado.
- En Fase 0, verifica el bootstrap con comandos reales del proyecto; no exijas un flujo de producto que todavía no existe ni inventes comandos.
- En fases posteriores, nunca marques ✅ por casillas prellenadas o afirmaciones no verificadas: exige evidencia del flujo funcional de punta a punta y de las reglas comunes.
- Si `Resultado funcional` dice «tengo el módulo X» y no «puedo hacer X», redivide la fase: está cortada por capa y no entrega una experiencia usable.
- Cuando se cierra una fase, comprímela a una o dos líneas y desarrolla tareas y criterios de la siguiente fase activa.
