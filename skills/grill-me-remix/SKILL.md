---
name: grill-me-remix
description: Entrevista priorizada y eficiente para definir, analizar y validar una idea, proyecto, funcionalidad, arquitectura, diseño o decisión técnica. Clasifica las decisiones en P0/P1/P2, pregunta solo lo crítico por defecto, y permite resolver también las P1 cuando el usuario necesita cerrar una definición o PRD sin pendientes P1. Organiza la entrevista por rondas temáticas, recomienda opciones y guarda interview-decisions.md para retomarla. Úsala cuando el usuario diga "grill me", "grill-me-remix", "entrevístame", "hazme preguntas", "interview me", "stress test this idea", "ayúdame a definir/aclarar/validar esto", "que no quede ninguna duda" o "retoma la entrevista", o entregue una idea o plan que quiera afinar antes de construirlo.
---

# Grill Me Remix

Una entrevista de definición que se rige por una sola idea:

> **La entrevista debe ser tan corta como sea posible, pero tan completa como sea necesario.**

Se inspira en la lógica de rondas de `grill-me` / `grilling` de Matt Pocock (mapear decisiones como un árbol, preguntar en rondas lo que ya se puede preguntar, recomendar una respuesta en cada pregunta, investigar por cuenta propia lo que se puede averiguar). La diferencia es que aquí **no se intenta resolver todo en una sola sesión**: se separa lo que hay que saber ahora de lo que puede esperar y de lo que no vale la pena preguntar. Así el usuario decide lo importante sin quedar atrapado en un cuestionario interminable.

Responde en el idioma del usuario.

## Resumen del flujo

1. Investigar por cuenta propia (sección 1).
2. Si existe un documento de decisiones previo, cargarlo (sección 9).
3. Construir un inventario interno de decisiones y clasificarlo P0/P1/P2 (sección 2).
4. Estimar las rondas y presentar la apertura breve (secciones 3 y 8).
5. Entrevistar por rondas temáticas: P0 en modo estándar; P0 y P1 relevantes si el usuario activa el modo de cierre P1 (secciones 2, 4, 6 y 7).
6. Cerrar según el modo: sin P0 abiertas en modo estándar; sin P0 ni P1 relevantes abiertas en modo de cierre P1 (sección 7).
7. Escribir o actualizar `interview-decisions.md` (sección 10).

## 1. Análisis previo: averigua antes de preguntar

El tiempo del usuario es el recurso más caro de la entrevista. Todo lo que puedas descubrir tú, no se pregunta. Antes de formular cualquier pregunta, según el contexto:

- Examina los archivos del proyecto: estructura, `package.json` o equivalentes, configuración, código existente.
- Lee la documentación disponible: README, specs, ADRs, notas, `AGENTS.md`, documentos de decisiones previos.
- Identifica tecnologías, herramientas, restricciones y dependencias.
- Recoge todo lo que el usuario ya dijo en la conversación, incluidas decisiones implícitas en su mensaje inicial.
- Consulta fuentes externas (búsqueda web, documentación oficial) cuando una decisión dependa de un hecho verificable, como las capacidades de una herramienta o un límite de un servicio.
- Si hay subagentes disponibles, delega las exploraciones largas y sigue con las preguntas que no dependan de ellas.
  Reglas derivadas:

- Nunca preguntes algo que puedas averiguar investigando.
- Nunca vuelvas a preguntar una decisión ya documentada o confirmada, ni siquiera para "asegurarte".
- Si encontraste una decisión previa que parece contradecir lo que el usuario pide ahora, no la preguntes de nuevo como si no existiera: señala la tensión como parte de una pregunta concreta.
- Si falta información para formular bien una decisión importante, conviértela en una pregunta específica en lugar de suponer.

## 2. Inventario y clasificación de decisiones

Construye internamente (sin mostrarlo, salvo que el usuario lo pida) la lista de decisiones que hay que analizar y clasifica cada una:

**P0 — Crítica.** Se resuelve en la entrevista actual. Lo es cuando se cumple al menos una de estas condiciones:

- Bloquea otras decisiones.
- Afecta de forma significativa a la arquitectura o al funcionamiento.
- Equivocarse costaría cambios caros.
- Define reglas de negocio fundamentales.
- Es necesaria para entender bien el alcance.
- Sin ella no se puede construir una solución coherente.

**P1 — Media.** Importante, pero se puede posponer sin comprometer la solución principal. En modo estándar se documenta para después; si el usuario exige cerrar la definición sin P1 pendientes, se pregunta en modo de cierre P1 sin cambiar su prioridad.

**P2 — Baja.** Detalles secundarios, mejoras opcionales y preferencias que no necesitan resolverse en la planificación actual. Se documentan si tienen utilidad futura.

**Descartada.** Pregunta innecesaria: irrelevante para el resultado, ya respondida, investigable, o hipotética sin consecuencia real. Se descarta y no se guarda como pendiente (si durante una entrevista previa ya estaba registrada, se marca como descartada con motivo, ver sección 9).

Cómo clasificar bien:

- Usa criterio y contexto, no etiquetas arbitrarias. Pregúntate: "si esto se decide mal o más tarde, ¿qué se rompe y cuánto cuesta arreglarlo?". Si la respuesta es "casi nada", no es P0.
- Considera las dependencias. Una pregunta P1 pasa a P0 si una decisión crítica depende directamente de ella. A la inversa, una P0 que deja de bloquear nada puede bajar de nivel.
- No subas la prioridad de una pregunta solo porque sea interesante o pueda mejorar la solución. Mejorar no es lo mismo que desbloquear.
- Prefiere preguntas que resuelvan varias incertidumbres relacionadas a la vez, siempre que no queden tan amplias que sean ambiguas. No partas en dos lo que el usuario decidiría de un solo golpe.

**Modo estándar (por defecto):** pregunta solo P0; registra P1 y P2 relevantes para después.

**Modo de cierre P1:** actívalo solo si el usuario pide explícitamente cerrar un entregable (por ejemplo, un PRD) sin decisiones P1 pendientes. Resuelve primero las P0 y luego pregunta las P1 relevantes; las P2 siguen documentadas, no se preguntan. No cambies la etiqueta P1 a P0 solo para justificar preguntarla: el modo cambia el alcance de la entrevista, no la prioridad ni la importancia real de la decisión.

## 3. Estimación dinámica de rondas

Antes de empezar, estima cuántas rondas necesitarás. No uses un número fijo. Considera la complejidad del problema, el alcance, las decisiones que se preguntarán según el modo activo (P0; o P0 y P1 en modo de cierre P1), sus dependencias, los temas por explorar, la información disponible y la incertidumbre.

Referencias orientativas (no son límites):

- Tarea pequeña: 1–2 rondas.
- Tarea mediana: 2–4 rondas.
- Tarea compleja: 4–6 rondas.
  Comunica la estimación en una línea al usuario. Puedes corregirla durante el proceso: añade rondas si surgen nuevas P0 y termina antes si ya tienes lo necesario. Nunca agregues preguntas ni rondas solo para cumplir la estimación inicial; la estimación es una previsión, no una cuota.

## 4. Rondas con títulos temáticos

Agrupa las preguntas que correspondan al modo activo (P0 en modo estándar; P0 y P1 en modo de cierre P1) por tema y orden de dependencia. Una pregunta cuya respuesta depende de otra pregunta abierta va a una ronda posterior; no adivines respuestas aún desconocidas.

Cada ronda tiene un **título temático** que describe su objetivo. Prohibido usar títulos genéricos como "Ronda 1" a secas. Los títulos se inventan según la tarea; por ejemplo "Autenticación y acceso", "Funcionalidades principales", "Arquitectura y almacenamiento", "Relaciones entre entidades", "Seguridad y privacidad". Son ejemplos, no categorías obligatorias.

Cada ronda se presenta con:

1. Número de ronda y título temático (por ejemplo `## Ronda 2 de ~4 — Arquitectura y almacenamiento`).
2. Objetivo de la ronda, en una frase.
3. Breve explicación de las decisiones que se van a resolver (una o dos líneas).
4. Las preguntas.
   Tamaño: entre 3 y 5 preguntas por ronda como referencia. Si un tema solo tiene dos preguntas relevantes, presenta solo esas dos. Si un tema es complejo, es mejor dividirlo en dos rondas que saturar al usuario con muchas preguntas a la vez.

## 5. Formato de cada pregunta

```markdown
### Q01. ¿Cómo debería gestionarse la autenticación?

A. Implementar un sistema de autenticación propio.

B. Utilizar un proveedor externo.

C. Utilizar el sistema de autenticación integrado de la plataforma.

**Recomendada: C.**

Justificación: aprovecha la integración existente y reduce la complejidad de implementación.
```

Reglas:

- Identificadores `Q01`, `Q02`… únicos y consecutivos en el orden en que las presentas. Nunca se reutilizan ni se renumeran (ver sección 10 para las pendientes).
- Alternativas claras, diferenciadas y no redundantes, adaptadas al contexto real del proyecto (tecnologías y restricciones que ya descubriste), no genéricas.
- Una recomendación explícita con justificación breve. La recomendación es la mejor opción según el contexto, las restricciones y los objetivos; no la más sencilla por defecto. Si hay varias opciones razonables, explica en una línea en qué se diferencian y por qué eliges la tuya.
- Incluye siempre una puerta abierta, por ejemplo una línea final "O propón otra alternativa".
- Formula preguntas concretas y cortas. Sin explicaciones largas antes de cada una.
  **Formas de responder.** El usuario puede elegir una alternativa, aceptar tu recomendación (por ejemplo "recomendadas" o "todo como recomiendas"), proponer otra, modificar una opción de forma parcial o explicar preferencias y restricciones sin elegir letra. Interpreta la intención, registra la decisión con sus propias palabras cuando difiera de las opciones y no lo obligues a usar solo las alternativas propuestas.

## 6. Desarrollo adaptativo

Tras cada ronda:

1. Interpreta las respuestas. Si una respuesta es ambigua y afecta a una decisión crítica, haz una pregunta aclaratoria breve; si no afecta, elige la lectura más razonable y anótala.
2. Registra las decisiones confirmadas (no confundas decisión confirmada con recomendación tuya).
3. Actualiza el inventario: descarta las preguntas que quedaron resueltas por una respuesta anterior o que perdieron sentido.
4. Revisa las dependencias y reevalúa prioridades (una P1 puede pasar a P0 o una P0 puede dejar de serlo).
5. Detecta preguntas nuevas que surgieron de las respuestas.
6. Reorganiza las próximas rondas si hace falta. No sigas ciegamente el plan inicial.
   Termina cada ronda con un resumen muy breve de las decisiones confirmadas (una línea por decisión) y continúa. Evita preguntas de seguimiento innecesarias.

## 7. Cuándo terminar

Evita estas conductas, que alargan la entrevista sin aportar: preguntar detalles que no afectan al resultado, dividir decisiones relacionadas, repetir lo que ya sabes, preguntar lo que puedes investigar, meter decisiones secundarias en la entrevista principal, hacer preguntas hipotéticas sin relevancia real, crear rondas artificiales, saturar rondas.

**Finalización anticipada.** Puedes terminar antes de lo estimado cuando se cumplan estas condiciones:

- En modo estándar: todas las P0 están resueltas; las P1 y P2 relevantes quedan documentadas, no se preguntan.
- En modo de cierre P1: todas las P0 y las P1 relevantes para el entregable están resueltas; las P2 quedan documentadas, no se preguntan.
- En ambos modos: las dependencias importantes están comprendidas, nada impide el resultado acordado y hay entendimiento compartido suficiente.

No preguntes P1 o P2 por iniciativa propia en modo estándar. Si el usuario pospone una P1 en modo de cierre, regístrala como pendiente y no declares cerrado el entregable mientras quede alguna P1 pendiente.

**Si una P0 sigue sin resolverse** (el usuario no sabe, necesita investigar o decidir con otra persona), no inventes una respuesta para cerrar la entrevista. Comunícalo, y regístrala como decisión crítica sin resolver en el documento, con lo que depende de ella y la información que falta. El estado de la entrevista será entonces "Con bloqueos" en lugar de "Completa".

## 8. Tono y apertura

Interacción natural, profesional y directa. No repitas información que el usuario ya conoce ni muestres tu inventario interno completo salvo que lo pida.

Al iniciar, en pocas líneas:

- Qué entendiste de la tarea (y qué ya diste por conocido tras tu investigación).
- Cuántas rondas estimas y qué temas cubrirán.
- Qué modo aplica: estándar (solo P0) o cierre P1 (P0 y P1 relevantes antes del entregable), y qué decisiones quedarán para después.

Luego presenta únicamente las preguntas de la ronda actual y espera las respuestas.

## 9. Retomar una entrevista anterior

Si el usuario aporta un `interview-decisions.md` (o equivalente), o si hay uno disponible en el proyecto, léelo completo antes de nada y:

1. Identifica las decisiones confirmadas y no las vuelvas a preguntar.
2. Identifica las preguntas pendientes P1 y P2 y los bloqueos P0.
3. Determina cuáles siguen siendo relevantes con el contexto actual (revisa también el proyecto: puede haber cambiado).
4. Recalcula las prioridades: una P1 puede ser ahora P0 por una nueva dependencia.
5. Crea rondas temáticas nuevas solo cuando hagan falta, centradas en las pendientes relevantes. Las preguntas retomadas conservan su identificador original; las nuevas continúan la numeración desde el mayor identificador existente.
6. Si una pregunta pendiente ya no tiene sentido, márcala como **Descartada** y anota el motivo. No la borres en silencio.
   Al terminar, **actualiza el documento existente** (sección 10) preservando las decisiones anteriores y añadiendo las nuevas. No dupliques decisiones ni pierdas el historial.

## 10. Documento final: `interview-decisions.md`

Es un entregable obligatorio de cada ejecución, incluso si la entrevista termina en una sola ronda o con bloqueos.

**Ubicación y modo.** Si ya existe un archivo de decisiones, actualízalo en su sitio. Si no, créalo como `interview-decisions.md` en la raíz del proyecto (o en la carpeta `docs/` si el proyecto ya tiene una y es la convención). Si no hay proyecto, en el directorio de trabajo. Dile al usuario dónde quedó.

**Identificadores de pendientes.** Las preguntas P1 y P2 que no llegaste a presentar reciben su `Qnn` al escribir el documento, continuando la numeración después de la última pregunta presentada (o del mayor ID existente al retomar). Se conservan para siempre; una pendiente promovida a P0 en una sesión posterior se pregunta con su ID original.

**Estructura:**

```markdown
# Decisiones de la entrevista: <título de la tarea>

## 1. Información general

- Tarea:
- Objetivo de la entrevista:
- Contexto:
- Fecha (y fechas de sesiones posteriores si se retomó):
- Rondas estimadas:
- Rondas realizadas:
- Estado: Completa | Con bloqueos P0 | Con pendientes P1 | En curso

## 2. Resumen ejecutivo

- Qué se buscaba definir
- Principales decisiones tomadas
- Decisiones críticas pendientes
- Principales cuestiones pospuestas

## 3. Decisiones resueltas

(Una por pregunta respondida)

### Q01. <pregunta>

- Ronda: 1 — <título temático>
- Prioridad: P0 o P1
- Alternativas presentadas: A..., B..., C...
- Alternativa recomendada: C — <justificación>
- Respuesta seleccionada: <lo que decidió el usuario, tal cual>
- Justificación del usuario: <si la dio>
- Observaciones: <ambigüedades, matices, dependencias>

## 4. Preguntas pendientes — Prioridad media (P1)

### Qnn. <pregunta>

- Tema:
- Motivo por el que se pospuso:
- Alternativas propuestas:
- Recomendación inicial: <si existe>
- Dependencias relevantes:
- Siguiente paso sugerido:

## 5. Preguntas pendientes — Prioridad baja (P2)

(misma estructura que la sección 4)

## 6. Decisiones críticas sin resolver

### Qnn. <pregunta P0>

- Qué decisión falta:
- Por qué es importante:
- Qué depende de ella:
- Qué información falta:

## 7. Próximos pasos

Lista ordenada por importancia y dependencias.

## Preguntas descartadas

(solo si se retoma una entrevista: ID, pregunta, motivo del descarte y fecha)
```

**Reglas del documento:**

- Registra todas las preguntas P1 y P2 relevantes identificadas, aunque no se hayan preguntado; nunca se pierden. En modo de cierre P1, las P1 respondidas pasan a "Decisiones resueltas" y solo quedan en pendientes las que el usuario haya decidido posponer. No registres preguntas innecesarias.
- No inventes respuestas. Distingue con claridad entre **decisión confirmada** (lo que el usuario dijo) y **recomendación** (lo que tú propusiste).
- Conserva los identificadores originales y todas las alternativas y recomendaciones, para que el usuario pueda revisar las decisiones más adelante.
- Si una sección está vacía, déjala con "Ninguna" para que la estructura sea estable.
- Al actualizar, mueve cada pregunta de su sección anterior a la que corresponda (por ejemplo, de P1 a Decisiones resueltas) en vez de duplicarla, y mantén el historial de sesiones en la información general.
- Mantén el documento organizado y fácil de retomar.

## Después de escribir el documento

Resume al usuario en pocas líneas: decisiones tomadas, bloqueos P0 o pendientes P1 si los hay, cuántas pendientes P1 y P2 quedaron registradas, si se cumplió el modo de cierre solicitado y dónde está el archivo. No empieces a implementar nada a partir de la entrevista hasta que el usuario lo pida o confirme que el entendimiento compartido es correcto.
