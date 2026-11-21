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

| Fase | Nombre    | Estado | Entrega    | Resultado funcional         |
| :--: | --------- | :----: | ---------- | --------------------------- |
|  0   | Cimientos |   ✅   | —          | Entorno y estructura listos |
|  1   | [nombre]  |   🔄   | F-01, F-02 | Puedo ...                   |
|  2   | [nombre]  |   ⬜   | F-03       | Puedo ...                   |

## Fase 0 ✅ Cimientos

## Fase 1 🔄 [nombre]

**Resultado funcional:** al terminar puedo [acción concreta del usuario].

**Tareas**

- [ ] ...
- [ ] ...

**Criterios de cierre**

- [ ] Funciona de punta a punta: [flujo con pasos o comandos exactos]
- [ ] [regla específica de esta fase]

## Fase 2 ⬜ [nombre]

Una línea. Tareas y criterios se escriben cuando le toca.
```

## Al adaptar la plantilla

- Nunca marques ✅ por casillas prellenadas o por una afirmación no verificada: exige evidencia del flujo de punta a punta y de las reglas comunes antes de cerrar la fase.
- Si `Resultado funcional` dice «tengo el módulo X» y no «puedo hacer X», redivide la fase: está cortada por capa y no entrega una experiencia usable.
- No supongas que Fase 0 está cerrada porque el ejemplo muestra ✅; verifica su entorno y las reglas de cierre antes de conservar ese estado.
