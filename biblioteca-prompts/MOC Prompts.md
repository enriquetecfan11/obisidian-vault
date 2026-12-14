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
- [[AGENTS.md por repositorio (living documentation)]] — prompt para crear un `AGENTS.md` en cada repositorio del workspace que indique cómo operar y cómo propagar los cambios al segundo cerebro.

## General

- [[LLM Prompts - Notas]] — nota general con una instrucción reutilizable para pedir al LLM que piense y dé su mejor respuesta.

## Prompts de sistema (Custom GPTs)

Los prompts de sistema de los Custom GPTs se quedan en su propio catálogo, `inteligencia-artificial/Custom GPTS/`, y no se mueven a esta biblioteca. El catálogo completo está en [[MOC Custom GPTs]].

- [[Analizador de Facturas]] — prompt para leer y desglosar facturas.
- [[Arquitecto IA]] — system prompt de arquitecto de soluciones IA.
- [[Asistente Gestor Dinamico]] — asistente de estrategia para el Gestor Dinámico de Contenido.
- [[Asistente Inversiones Financieras]] — asistente de informes de inversiones.
- [[Creador Visual]] — genera prompts visuales educativos e ilustraciones.
- [[Experto Fraseologia Aérea]] — experto en fraseología aeronáutica.
- [[Experto SEO - Wordpress]] — experto en redacción SEO y WordPress.
- [[Experto en Arduino]] — experto en programación de Arduino.
- [[Experto en RRHH]] — experto en recursos humanos.
- [[Experto en generación de imágenes]] — prompts de imagen para Flux y Stable Diffusion.
- [[Extracto Inteligente de Datos PDF para Productos]] — extrae productos y servicios de un PDF.
- [[GPT Maestro]] — crea instrucciones para otros GPTs personalizados.
- [[Generador de Documentos]] — genera preguntas a partir de documentos.
- [[Generador de Preguntas y Respuestas Contextuales]] — prompts de Q&A contextual.
- [[Generador de archivos RAG]] — prepara archivos de preguntas y respuestas para RAG.
- [[Infografias GPT]] — genera prompts visuales e infografías.
- [[Instructor de Drones]] — instructor de drones.
- [[LLM-as-Judge]] — prompts de sistema para evaluar respuestas con un LLM como juez.
- [[Ghostwriter de LinkedIn]] — ghostwriter de LinkedIn, versión ampliada.
- [[Linkedin Ghostwriter]] — ghostwriter de LinkedIn, versión base.
- [[inteligencia-artificial/Custom GPTS/Thumbnail Builder|Thumbnail Builder]] — miniaturas de LinkedIn (versión en la raíz de Custom GPTS).
- [[inteligencia-artificial/Custom GPTS/Linkedin Agents/Thumbnail Builder|Thumbnail Builder (LinkedIn Agents)]] — variante en LinkedIn Agents.
- [[Meteorólogo Experto]] — análisis de datos meteorológicos.
- [[Rag Generator Master]] — prepara archivos de preguntas y respuestas para RAG.
- [[Ticket App]] — extrae datos de tickets de compra.
- [[preguntas-y-respuestas]] — genera preguntas y respuestas a partir de documentos.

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
