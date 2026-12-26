---
title: Dataset de LinkedIn
tags:
  - dataset
  - linkedin
date_created: 2026-12-13
---

# Dataset de LinkedIn

Dataset de **249 posts originales** del LinkedIn personal de Enrique Rodriguez Vela, extraídos el 13/12/2026 desde la pestaña de actividad del perfil.

- **Archivo:** `linkedin_dataset.jsonl`, que es una excepción a la regla de solo .md, pedida por Kike.
- **SHA-256:** `129cad3203bb3de4ddeedb7183a782009726f5fa9e8e4b1dedbc306171f42193`
- **Notas por post:** `posts/` tiene una nota por cada línea del JSONL, con las métricas en el frontmatter y el texto literal en el cuerpo. `linkedin_posts.base` las muestra como tabla, por fecha y por likes.
- Auditoría del dataset: [[audit]]

## Formato

JSON Lines en UTF-8, con un objeto por línea, ordenado de más reciente a más antiguo.

| Campo | Significado |
|---|---|
| `id` | URN de LinkedIn (`urn:li:activity:…`, `urn:li:share:…` o `urn:li:ugcPost:…`) |
| `date` | Fecha de publicación en ISO-8601 UTC, decodificada del ID numérico |
| `text` | Texto literal del post, con emojis, saltos de línea y hashtags |
| `url` | `https://www.linkedin.com/feed/update/<urn>/` |
| `likes`, `comments`, `reposts` | Contadores visibles en el momento de la extracción |

`null` significa que el dato no estaba disponible. Hay 68 posts sin URN, así que no tienen `id`, `url` ni `date`.

## Filtros

Se han excluido los reshares sin texto propio, las publicaciones sin texto y los duplicados. De 485 tarjetas de actividad quedan 249 posts.

## Limitaciones

- Las fechas van de 2022-03 a 2026-12. Faltan los posts de hace más de unos 5 años, porque la extracción se detuvo cuando LinkedIn se colgaba.
- Un 0 en las métricas puede significar que el contador estaba oculto, y las cifras pueden haber cambiado desde la extracción.
- Dos textos conservan saltos de línea `\r\n` por fidelidad literal.

## Newsletter de LinkedIn

Dataset de las **43 ediciones** de la newsletter de LinkedIn «Mantente al día con la IA», del 2024-11-04 al 2026-06-15.

- **Archivo:** `linkedin_newsletter.jsonl`, junto al dataset de posts.
- **SHA-256:** `8b579bd33982a8d1797a0722a7f9dc4d6f7e071bc315eadac46e84c20bc2218d`
- **Notas:** una nota por edición en `redes-sociales/linkedin/newsletter/ediciones/`, indexadas en [[MOC Newsletter - Mantente al día con la IA]].

JSON Lines en UTF-8, un objeto por edición, con los campos `index`, `date`, `date_iso`, `title`, `url`, `likes`, `comments`, `word_count`, `char_count` y `markdown`.

## Relacionado

- [[Panel de publicaciones]]
- [[MOC LinkedIn]]
