# Agent Skills

Colección personal de skills para agentes de código, organizadas para poder instalarse con [`skills`](https://github.com/vercel-labs/skills), la CLI de [skills.sh](https://skills.sh). Cada skill tiene su propio `SKILL.md` y puede incluir referencias de apoyo.

## Skills disponibles

| Skill                                                                          | Para qué sirve                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`design-reference-implementer`](skills/design-reference-implementer/SKILL.md) | Rediseña una interfaz o componente completo a partir de una referencia visual. Propone una especificación breve que el usuario aprueba antes de implementar y verifica el resultado con el flujo de navegador del proyecto. |
| [`grill-me-remix`](skills/grill-me-remix/SKILL.md)                             | Conduce entrevistas priorizadas para definir o validar ideas, proyectos, funcionalidades, arquitectura y decisiones. Clasifica preguntas P0/P1/P2 y puede guardar `interview-decisions.md` para retomar la definición.      |
| [`project-docs`](skills/project-docs/SKILL.md)                                 | Crea y mantiene documentación coherente del proyecto: instrucciones y memoria para agentes, PRD, roadmap, changelog, diseño, arquitectura, planes y documentación de API.                                                   |
| [`spectrum`](skills/spectrum/SKILL.md)                                         | Recomienda y aplica direcciones visuales para landing pages y aplicaciones web, tomando en cuenta preferencias, assets y convenciones del proyecto. Incluye un catálogo de 22 estilos con prompts y ejemplos.               |

### ¿Qué skill de diseño elegir?

Son skills independientes y no se invocan entre sí:

- Usa **`design-reference-implementer`** cuando la tarea principal sea reconstruir o rediseñar una interfaz a partir de una referencia visual y quieras aprobar una especificación antes de los cambios.
- Usa **`spectrum`** cuando quieras elegir una dirección visual, explorar estilos o aplicar uno de sus estilos al proyecto. También puede analizar una captura como evidencia visual, sin depender de la otra skill.

## Requisitos

Se necesita Node.js y `npx`. Los comandos siguientes usan este repositorio de GitHub: `Johan409IA/skills`.

## Instalar

```sh
# Ver las skills que ofrece el repositorio
npx skills add Johan409IA/skills --list

# Elegir skills y agentes de forma interactiva
npx skills add Johan409IA/skills

# Instalar todas las skills en todos los agentes compatibles
npx skills add Johan409IA/skills --all

# Instalar una skill concreta
npx skills add Johan409IA/skills --skill spectrum

# Instalar varias skills concretas
npx skills add Johan409IA/skills --skill spectrum --skill project-docs

# Elegir los agentes de destino
npx skills add Johan409IA/skills --skill spectrum --agent claude-code --agent codex

# Instalar en el ámbito global del usuario, disponible entre proyectos
npx skills add Johan409IA/skills --skill spectrum --global
```

Sin `--global`, la CLI instala las skills en el ámbito del proyecto. Si no indicas agentes, la CLI permite seleccionarlos interactivamente; consulta `npx skills add --help` para las opciones y los identificadores de agentes disponibles en tu versión.

## Gestionar instalaciones

```sh
# Listar las skills instaladas en el proyecto
npx skills list

# Listar las instalaciones globales
npx skills list --global

# Comprobar si hay actualizaciones o cambios locales
npx skills check

# Actualizar las skills instaladas
npx skills update

# Actualizar una skill concreta
npx skills update spectrum

# Descubrir skills nuevas en las fuentes ya instaladas y actualizar
npx skills update --discover

# Desinstalar una skill
npx skills remove spectrum
```

`skills check` puede devolver código de salida `1` cuando detecta actualizaciones o cambios locales; tenlo en cuenta si lo usas en CI. La CLI puede cambiar sus opciones: `npx skills --help` muestra la sintaxis disponible. Revisa el contenido y el origen de una skill antes de instalarla.

## Estructura

```text
.
├── AGENTS.md
├── LICENSE
├── README.md
└── skills/
    ├── design-reference-implementer/
    │   ├── SKILL.md
    │   └── references/
    ├── grill-me-remix/
    │   └── SKILL.md
    ├── project-docs/
    │   ├── SKILL.md
    │   └── references/
    └── spectrum/
        ├── SKILL.md
        └── references/
            └── preferences/
                ├── catalog.md
                └── examples/
```

Cada carpeta directamente bajo `skills/` es una skill instalable y su nombre debe coincidir con `name` en el frontmatter. Los archivos largos y ejemplos específicos van en `references/` y se enlazan desde `SKILL.md` para cargarlos solo cuando hacen falta.

## Añadir una skill

1. Crea `skills/<nombre>/SKILL.md`. Usa un nombre en minúsculas, con guiones si hacen falta, y haz que coincida exactamente con el nombre de la carpeta.
2. Incluye frontmatter válido con `name` y una `description` que diga qué hace la skill, cuándo usarla y términos que ayuden a encontrarla.

   ```markdown
   ---
   name: nombre-de-la-skill
   description: Qué hace, cuándo usarla y qué tareas o términos cubre.
   ---
   ```

3. Deja en `SKILL.md` el enrutado, las decisiones y el flujo de trabajo. Mueve ejemplos y material extenso a `references/`, con instrucciones claras sobre cuándo leer cada archivo.
4. Añade la skill a la tabla de arriba y verifica que los enlaces y nombres coincidan.
5. Publica los cambios en el repositorio. Para descubrir skills nuevas desde una fuente ya instalada, ejecuta `npx skills update --discover`.

## Licencia

Este repositorio se distribuye bajo la licencia [MIT](LICENSE).
