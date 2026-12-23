---
title: Rutinas y cronjobs
tags:
  - automatizacion
  - agentes
  - rutinas
  - infraestructura
date_created: 2026-11-03
date_modified: 2026-12-23
status: active
---

# Rutinas y cronjobs

Índice general de las rutinas programadas de todos los agentes y de los cronjobs conocidos. Se mantiene actualizado en esta nota; no se crean notas nuevas con fecha. Última actualización: 23/12/2026 (revisión de agentes, rutinas y optimización de consumo pedida por Kike a través de Arvis). Lo recopiló Arvis a petición de Kike. Todos los horarios están en hora de Madrid.

## Timeline

### Diario
- **03:00** — Scribe · Sincronizar vault a Hindsight
- **07:30** — Nexo · Resumen de noticias
- **08:40** — Mac mini · Backup de Agent Desk (script determinista, diario; la rutina de Notis está en pausa)
- **09:00** — Booki · bookmark-digest (mar y vie, en pausa)
- **09:02** — Dixi · Resumen diario de agenda
- **09:02** — Darío · Resumen diario de agenda
- **12:00** — Warren · Cripto Bitcoin y Ethereum (sáb y dom)
- **13:00** — Nexo · Alerta crítica de mediodía (solo alertas críticas)
- **18:00** — Nexo · Resumen de noticias (solo novedades)
- **19:00** — Dixi · Recordatorio Supabase Biavent (jueves)
- **19:00** — Dixi · Recordatorio Stripe Nundu (días 1 y 15)
- **19:00** — Darío · Recordatorios Supabase y Stripe
- **22:30** — Warren · Mercados (entre semana, tras el cierre de Wall Street)
- **23:00** — Scribe · Actualizar Obsidian Vault

## Grok Bot

Índice de agentes: [[Grok Bot]].

### Nexo · Noticias — [[Nexo - Noticias]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Resumen de noticias (7:30 h) | Todos los días, 07:30 | Resumen completo del día. | Activa (última OK: 23/12, 07:31) | 23/12/2026 |
| Alerta crítica de mediodía (13 h) | Todos los días, hacia las 13:00 (±15 min) | Solo alertas críticas. | Activa (última OK: 23/12, 12:51) | 23/12/2026 |
| Resumen de noticias (18 h) | Todos los días, hacia las 18:00 (±15 min) | Solo novedades. | Activa (última OK: 23/12, 18:23) | 23/12/2026 |
| Resumen de noticias (9, 14, 17 y 21 h) | Todos los días, 09:00, 14:00, 17:00 y 21:00 | Pasadas anteriores al rediseño del 16/12/2026. | Sustituida el 16/12/2026 por las tres rutinas anteriores | 16/12/2026 |

Desde el rediseño del 16/12/2026, Nexo tiene **3 rutinas activas** (07:30, 13:00 y 18:00), que sustituyen a las antiguas pasadas de las 09:00, 14:00, 17:00 y 21:00. El enfoque son ideas de calidad para los posts de LinkedIn de Kike: como máximo 3 por sección, cada una con titular, «Por qué importa:», «Ángulo LinkedIn:» y enlace; si no hay nada que merezca la pena, no envía. Temas: IA (prioridad), agentes de IA, DevOps, tecnología y desarrollo de software, y **ciberseguridad** (añadida el 16/12/2026). La deduplicación se hace con `/workspace/nexo/historial.json`, agrupando fuentes del mismo tema (antes solo `news-history.md`).

### Darío · Mi diario personal — [[Darío - Diario personal]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Resumen diario de agenda | Todos los días, 09:02 | Resumen de la agenda del día. | Activa | 03/11/2026 |
| Recordatorio: Revisar Supabase Biavent | Jueves, 19:00 | Recordatorio para revisar Supabase de Biavent. | Activa | 03/11/2026 |
| Recordatorio: Revisar Stripe Nundu | Días 1 y 15 de cada mes, hacia las 19:00 (±15 min) | Recordatorio para revisar Stripe de Nundu. | Activa | 03/11/2026 |

### Warren · Inversor en valor — [[Warren - Inversor en valor]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Mercados: 7 Magníficas + Anthropic + cripto + Brent (entre semana) | De lunes a viernes, hacia las 22:30 (±10 min), tras el cierre de Wall Street | Precio, % del día y % en el año de las 7 Magníficas, Anthropic, cripto y Brent, con un comentario al estilo Buffett. Desde el 16/12/2026 hay una sola pasada diaria; se eliminó la de las 15:15. | Activa (última OK: 22/12, 22:36) | 23/12/2026 |
| Cripto fin de semana: Bitcoin y Ethereum | Sábados y domingos, hacia las 12:00 (±15 min) | Precio y % en 24 h, 7 días y en el año. | Activa (última OK: 20/12, 12:19) | 23/12/2026 |

### Notis · AgentDesk — [[Notis - AgentDesk]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Backup de Agent Desk en Obsidian | Cada 2 días (días impares del mes), 09:00 (±30 min) | Leía Agent Desk en modo solo lectura a través de mara-core y se lo pasaba a Atlas para actualizar [[Copia Agent Desk]]. Solo avisaba si fallaba. | **En pausa** desde el 16/12/2026 (última ejecución: 15/12, 08:35) | 23/12/2026 |

Desde el 16/12/2026 el backup diario lo ejecuta un **script determinista en el Mac mini**, no una rutina de agente:

| Nombre | Dónde | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|---|
| Backup de Agent Desk (`~/agentdesk-backup/`, launchd `com.kike.agentdesk-backup`) | Mac mini | Diario, 08:40 | Actualiza `copia agentdesk/` ([[Copia Agent Desk]]) con el mismo formato y ubicación. Solo procesa los cambios desde la última ejecución correcta, evita duplicados y guarda un log de cada resultado. No usa modelo ni pasa por Notis → Atlas. | Activo; solo envía una notificación de macOS si falla | 23/12/2026 |

Notis queda para consultas de Agent Desk de solo lectura bajo demanda.

### Booki — [[Booki - Bookmarks de X]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| bookmark-digest | Martes y viernes, hacia las 09:00 (±15 min) | Lee los bookmarks de X y sus carpetas, guarda el estado, manda un resumen priorizado por IA, growth y producto, y le pasa a Atlas los nuevos para [[Bookmarks de X]]. | **En pausa** (nunca se ha ejecutado; sigue en pausa a 23/12/2026) | 23/12/2026 |

### Agentes sin rutinas

- [[Arvis - El jefe]]: ninguna fija. La rutina puntual «Comparar consumo de Atlas tras los cambios» se ejecutó el 23/12/2026 a las 10:00 (correcta) y quedó en pausa.
- [[Atlas - Notas]]: ninguna. Trabaja bajo demanda.
- [[Pixel - Experto en Redes]]: ninguna fija. Tuvo 2 rutinas puntuales, ya ejecutadas y en pausa: «Inkling 2 Mini» (27/11/2026, 14:00) y «criptografía poscuántica» (03/12/2026, 14:00).
- [[Link - LinkedIn]]: ninguna conocida.
- [[Sirius - Homelab]]: ninguna conocida.

Optimización de consumo de los agentes (16–23/12/2026): ver [[Grok Bot#Optimización de consumo (16–23/12/2026)]].

## MaraOS

- [[Mara OS]] — software MaraOS
- [[INFRA]] — mapa de la infraestructura del homelab

| Nombre | Dónde | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|---|
| Sincronizar vault Obsidian → Hindsight (`sync_vault.sh`) | Homelab (`mara-core`), mantenido por Orion | **Pendiente de confirmar con Orion:** diario a las 03:00 (`0 3 * * *`, cron de usuario, según [[INFRA]]); o cron en Hermes a las 23:00 (según la tarea de Agent Desk) | `git pull` del vault, sube las notas nuevas o modificadas al banco `obsidian` de Hindsight, borra las eliminadas y verifica con `hindsight_recall.sh`. | Activo según INFRA; horario sin confirmar | 03/11/2026 |

## HermesAgent

Índice: [[HermesAgent]]. Cómo crear tareas programadas en Hermes está en [[Guía Racks Academy - Instalar Hermes]].

No hay rutinas conocidas.

## OpenBot

Índice: [[OpenBot]].

### Scribe · Notas — [[Scribe - Notas]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Actualizar Obsidian Vault | Diario, 23:00 | `git pull` en `/Users/enriquetecfan/Documents/obisidian-vault`, resuelve conflictos conservando ambas versiones, reporta commit/archivos/error. | Activa | 03/11/2026 |
| Sincronizar vault → Hindsight | Diario, 03:00 | Sincroniza el vault con Hindsight vía `sync_vault.sh` (homelab). | Activa | 03/11/2026 |

### Dixi · Mi diario personal — [[Dixi - Diario personal]]

| Nombre | Horario | Qué hace | Estado | Última actualización |
|---|---|---|---|---|
| Resumen diario de agenda | Diario, 09:02 | Consulta el calendario vía `openbot_browser` y resume eventos de hoy. | Activa | 03/11/2026 |
| Recordatorio: Revisar Supabase Biavent | Jueves, 19:00 | Recordatorio para revisar Supabase de Biavent. | Activa | 03/11/2026 |
| Recordatorio: Revisar Stripe Nundu | Días 1 y 15, 19:00 | Recordatorio para revisar Stripe de Nundu. | Activa | 03/11/2026 |

### Agentes sin rutinas

- [[Altair - El jefe]]: ninguna propia.

## Relacionado

- [[Grok Bot]]
- [[INFRA]]
- [[INFRA - Mapa de la infraestructura]]
- [[Mara OS]]
- [[HermesAgent]]
- [[OpenBot]]
- [[Copia Agent Desk]]
- [[MOC Automatizaciones]]
- [[Calendario de rutinas]]
