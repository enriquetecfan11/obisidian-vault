---
title: Atlas - Procedimiento del vault
tags:
  - agentes
  - grok-bot
  - atlas
  - procedimiento
  - obsidian
date_created: 2026-12-16
date_modified: 2026-12-23
status: active
---

# Atlas · Procedimiento del vault

Convenciones del vault de Obsidian de Kike que sigue Atlas al organizar, crear y actualizar notas. Se mantiene en esta nota; no se crean copias con fecha. Ver también [[Atlas - Notas]].

## Ubicación y sincronización

- El vault canónico está en el Mac mini de Kike: `/Users/enriquetecfan/Documents/obisidian-vault`.
- Remoto: repositorio GitHub `enriquetecfan11/obisidian-vault`, rama `main`. **El repositorio es público.**
- Los commits y el push se hacen en el Mac mini, que tiene las credenciales de git.
- En el box de los agentes hay un clon de lectura para buscar: `/workspace/obsidian-vault`.

## Mapa de carpetas

| Carpeta o nota | Contenido |
|---|---|
| `biblioteca-prompts/` | Prompts reutilizables de Kike, por categorías: `redes-sociales/`, `imagenes/`, `analisis-y-noticias/`, `agentes-y-desarrollo/` y `general/`. Índice: [[MOC Prompts]]. |
| `inteligencia-artificial/Custom GPTS/` | Catálogo de Custom GPTs ([[MOC Custom GPTs]]). Se quedan aquí y solo se enlazan desde [[MOC Prompts]], en «Prompts de sistema (Custom GPTs)». |
| `redes-sociales/linkedin/` | Notas de posts de LinkedIn (`Post LinkedIn - <tema> - AAAA-MM-DD.md`), [[MOC LinkedIn]] y la Base `Posts LinkedIn.base`. |
| `redes-sociales/linkedin/adjuntos/` | Imágenes de los posts, con el mismo nombre que su nota, incrustadas bajo `## Imagen`. |
| `redes-sociales/Panel de publicaciones.md` | Control de publicaciones: programados, publicados, borradores pendientes, métricas y aprendizajes. |
| `redes-sociales/Calendario de publicaciones.md` | Solo la agenda: fecha, hora, red, post y estado. Sin vista mensual. Se añade cada post que se programa. |
| `redes-sociales/twitter/bookmarks/` | Bookmarks de X que envía Booki, una nota por tema, e índice [[Bookmarks de X]]. |
| `dataset/` | Dataset de LinkedIn (`linkedin_dataset.jsonl`), su `README.md`, `audit.md`, notas por post en `posts/` y `linkedin_posts.base`. |
| `copia agentdesk/` | Copia de seguridad de Agent Desk. Índice: [[Copia Agent Desk]]. |
| `programacion/Devops/` | DevOps ([[MOC DevOps]]). Kubernetes en `programacion/Devops/Kubernetes/` con [[MOC Kubernetes]], `Conceptos/`, `Comandos/` y `Recursos.md`. No se duplica en otras carpetas. |
| `Agentes/` | Una nota por agente (`Agentes/Grok Bot/`, `HermesAgent/`, `MaraOS/`, `OpenBot/`). |
| `Agentes/Rutinas y cronjobs.md` | Índice maestro de todas las rutinas y cronjobs de los agentes. Se actualiza esta nota; no se crean notas nuevas con fecha. |

## Tipos de fichero

El vault solo guarda ficheros Markdown (`.md`), con estas excepciones:

- imágenes de posts en `redes-sociales/<red>/adjuntos/`;
- Obsidian Bases (`.base`);
- ficheros de datos en `dataset/` (desde el 13/12/2026).

## Sin secretos ni IPs

- Nunca se escriben secretos, tokens, contraseñas ni IPs de LAN o de Tailscale en claro, porque el repositorio es público.
- En las notas del homelab se usa `$HERMES_IP` o un marcador en lugar de la IP.
- Antes de cada commit se revisa el diff en busca de secretos e IPs.

## Prompts nuevos

1. Se guarda el texto exacto que manda Kike.
2. Se crea la nota en la categoría que corresponda con la plantilla de [[MOC Prompts]]: frontmatter con tags `prompt` + categoría, `uso:` y `fecha`; `## Prompt` con el texto byte a byte en un bloque de 4 acentos graves; `## Variables` y `## Notas`.
3. Se comprueba por hash que el texto no ha cambiado.
4. Se enlaza en la sección de su categoría de [[MOC Prompts]].
5. Los prompts de documentación y desarrollo van en `agentes-y-desarrollo/`.

## Notas de posts

- Incluyen el texto del post y una sección `## Prompt de imagen`, cada uno en un bloque de código copiable.
- La imagen va en `redes-sociales/<red>/adjuntos/` con el nombre de la nota y se incrusta bajo `## Imagen`.
- Las imágenes son horizontales, en torno a 16:9 (como 1672 × 940), y llevan texto, por ejemplo el título. El prompt de imagen debe reflejarlo.
- Si el post se programa, se añade también a [[Calendario de publicaciones]].

## Bookmarks de X (Booki)

1. Refrescar el staging desde el vault.
2. Ejecutar `/workspace/bookmarks-x/to-obsidian.py`.
3. Copiar las notas a `redes-sociales/twitter/bookmarks/`.
4. Commit y push.

## Copia de Agent Desk

- Desde el 16/12/2026 la copia la hace un script determinista en el Mac mini (`~/agentdesk-backup/`, todos los días a las 08:40, hora de Madrid), que solo avisa si falla. La rutina anterior de Notis está en pausa, no borrada.
- Cuando la copia llegaba de Notis, Atlas la verificaba contra `copia agentdesk/`: sustituir lo que cambió, añadir lo nuevo y quitar lo que ya no existe. Si no había cambios materiales, solo se actualizaban la fecha y el registro de cambios de [[Copia Agent Desk]].
- La clave de Hermes en «Hermes Homelab Api» se queda siempre redactada; nunca se recupera en claro.
- A Kike solo se le avisa si algo falla.

## Commits

- Un commit por tarea terminada, con mensaje descriptivo.
- No se hace commit si no hay cambios reales, pero se conserva siempre cualquier cambio real de contenido.
- Después de cualquier cambio en el vault, commit y push a `origin main`.
- Antes de editar, `git pull` (o rebase) para evitar conflictos.
- No se pisan, confirman ni descartan cambios de Kike sin subir o sin confirmar; se le pregunta.
- Si el Mac mini está desconectado, no se toca y se informa.
- Nunca se borra información importante sin autorización.

## Clon del box y scripts

Herramientas en `/workspace/atlas-tools/` (documentadas en su `README.md`):

- `sync.sh [HEAD_DEL_MAC]`: compara el clon con `origin main`, hace pull solo si está desfasado y regenera el índice si cambió el HEAD. Se ejecuta antes de responder.
- `build-index.py`: genera `index.json` con rutas, títulos, tags, alias, encabezados con su rango de líneas y hashes.
- `search.py`: busca por título, alias, tag, ruta o encabezado (y contenido con `--content`).
- `section.py <nota> <encabezado>`: muestra solo esa sección.
- `add-prompt.py`: crea notas de prompt con la plantilla y verifica el texto por hash.

Se lee solo la sección necesaria y se reutilizan respuestas mientras el commit no cambie. El clon es de solo lectura: los cambios se preparan y se confirman en el Mac mini.

## Consumo (desde el 16/12/2026)

Cambios aplicados el 16/12/2026 para reducir el consumo de Atlas, sin borrar memoria ni historial:

- Atlas resuelve las tareas sencillas (una nota, una consulta, una edición) directamente. Para cada tarea independiente usa un ayudante nuevo, y solo lo reanuda para continuar esa misma tarea. El ayudante antiguo acumulaba 1.158 entradas, unos 3,2 MB y 68 encargos.
- Trabaja desde el clon local `/workspace/obsidian-vault`, con el índice `/workspace/atlas-tools/index.json` y los scripts de `/workspace/atlas-tools/`.
- Un commit por tarea terminada, sin commits vacíos.
- Los avisos informativos a otros agentes van con prioridad baja y no se envían confirmaciones innecesarias.
- Las transformaciones con reglas fijas se hacen con scripts guardados y reutilizables.

Mediciones y resto de cambios de consumo de los agentes: [[Grok Bot#Optimización de consumo (16–23/12/2026)]].

## Relacionado

- [[Atlas - Notas]]
- [[Grok Bot]]
- [[Rutinas y cronjobs]]
- [[MOC Prompts]]
