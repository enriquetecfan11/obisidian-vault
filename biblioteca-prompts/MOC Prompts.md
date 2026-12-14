---
title: MOC Prompts
type: moc
tags:
  - prompt
  - documentacion
  - ia
  - pkm
date_created: 2026-12-14
date_modified: 2026-12-14
---

# MOC Prompts

Biblioteca de prompts reutilizables del vault. Cada categoría es una subcarpeta de `biblioteca-prompts/`. Los prompts nuevos se guardan en la categoría que les corresponda; si no encajan en ninguna, van a `general/`.

## Estructura

- `redes-sociales/` — prompts para planificar o escribir contenido social
- `imagenes/` — prompts para generar imágenes
- `analisis-y-noticias/` — prompts para analizar noticias o datos
- `agentes-y-desarrollo/` — system prompts de agentes y flujos de desarrollo
- `general/` — prompts que no encajan en las categorías anteriores

## Redes sociales

- [[linkedin-ghostwriter-prompt]] — prompt base para escribir posts de LinkedIn con el estilo de Quique a partir del histórico CSV.
- [[Prompt RRSS]] — prompt para planificar contenidos de redes sociales de martes y jueves sin repetir temas anteriores.

## Imágenes

- [[Biblioteca de Prompts para Generación de Imágenes IA]] — biblioteca de prompts de ejemplo para generar imágenes con IA, agrupados por estilo.

## Análisis y noticias

- [[Prompt Analizador Noticias]] — prompt de sistema para puntuar noticias empresariales en JSON por impacto, relevancia y sentimiento.

## Agentes y desarrollo

- [[Mara Scrum - Prompt]] — system prompt de Mara como Scrum Master/PO en OpenClaw, con daily, weekly y Linear.
- [[Documentar repositorio (docs y Docker)]] — prompt para documentar un único repositorio: carpeta `/docs` (arquitectura, setup, referencia y despliegue con Docker) y `README.md`.
- [[Documentar proyectos (workspace multi-repo)]] — prompt para consolidar la documentación de varios repositorios en un «segundo cerebro» técnico centralizado.

## General

- [[LLM Prompts - Notas]] — nota general con una instrucción reutilizable para pedir al LLM que piense y dé su mejor respuesta.

## Cómo añadir un prompt

1. Crea una nota en la subcarpeta de su categoría.
2. Usa este frontmatter y este cuerpo:

````markdown
---
tags:
  - prompt
  - <categoria>
uso: "<para qué sirve, en una línea>"
modelo: "<modelo o herramienta, opcional>"
fecha: YYYY-MM-DD
---

## Prompt

```text
<texto del prompt, sin cambiarlo>
```

## Variables

- `<variable>` — qué hay que sustituir

## Notas

- Cuándo usarlo, límites o variantes.
````

3. Enlázalo en la sección de su categoría de esta nota.

## Relacionado

- [[MOC Inteligencia Artificial]]
- [[MOC Custom GPTs]]
