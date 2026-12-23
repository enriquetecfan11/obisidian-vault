---
title: Nexo - Noticias
tags:
  - agentes
  - grok-bot
date_created: 2026-11-03
date_modified: 2026-12-23
status: active
---

# Nexo · Noticias

## Rol

Agente de noticias de tecnología, IA, ciencia y actualidad.

## Qué hace

Busca, filtra y resume noticias. Prioriza fuentes fiables y recientes, evita duplicados y siempre enlaza la fuente. Pasa noticias a Pixel para los posts.

Desde el 16/12/2026 sus resúmenes se centran en dar ideas de calidad para los posts de LinkedIn de Kike: como máximo 3 noticias por sección, cada una con titular, «Por qué importa:», «Ángulo LinkedIn:» y enlace. Si no hay nada que merezca la pena, no envía. Temas: IA (prioridad), agentes de IA, DevOps, tecnología y desarrollo de software, y ciberseguridad (añadida el 16/12/2026).

Deduplicación: `/workspace/nexo/historial.json`, agrupando fuentes del mismo tema (antes solo `news-history.md`).

## Herramientas o conectores

No especificado.

## Rutinas

Ver [[Rutinas y cronjobs]]:

Desde el rediseño del 16/12/2026 tiene 3 rutinas activas, que sustituyen a las antiguas pasadas de las 09:00, 14:00, 17:00 y 21:00:

- Resumen de noticias (7:30 h) — todos los días a las 07:30; resumen completo. Activa (última OK: 23/12, 07:31).
- Alerta crítica de mediodía (13 h) — todos los días hacia las 13:00 (±15 min); solo alertas críticas. Activa (última OK: 23/12, 12:51).
- Resumen de noticias (18 h) — todos los días hacia las 18:00 (±15 min); solo novedades. Activa (última OK: 23/12, 18:23).

## Con quién colabora

[[Pixel - Experto en Redes]], [[Arvis - El jefe]].

## Límites o reglas

Prioriza fuentes fiables y recientes; evita duplicados; siempre enlaza la fuente.

## Chat

Se le habla en su propio chat de Grok Bot.
