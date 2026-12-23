---
title: Notis - AgentDesk
tags:
  - agentes
  - grok-bot
date_created: 2026-11-03
date_modified: 2026-12-23
status: active
---

# Notis · AgentDesk

## Rol

Consultas de solo lectura del Agent Desk de Kike (proyectos, tareas, notas, delegaciones). Hasta el 16/12/2026 también se encargaba de su copia de seguridad en Obsidian.

## Qué hace

Lee Agent Desk en modo solo lectura vía el conector mara-core. Hasta el 16/12/2026 se lo pasaba a Atlas para actualizar `copia agentdesk/` ([[Copia Agent Desk]]) y solo avisaba si algo fallaba.

Desde el 16/12/2026 el backup diario lo ejecuta un script determinista en el Mac mini (`~/agentdesk-backup/`, launchd `com.kike.agentdesk-backup`, todos los días a las 08:40, hora de Madrid). Solo procesa los cambios desde la última ejecución correcta, evita duplicados, guarda un log de cada resultado y solo envía una notificación de macOS si falla. No usa modelo ni pasa por Notis → Atlas. Notis queda para consultas de Agent Desk de solo lectura bajo demanda.

## Herramientas o conectores

- mara-core (Agent Desk, solo lectura)

## Rutinas

Ver [[Rutinas y cronjobs]]:

- Backup de Agent Desk en Obsidian — cada 2 días (días impares del mes) a las 09:00 (±30 min). **En pausa** desde el 16/12/2026 (última ejecución: 15/12, 08:35).

El backup diario es ahora el script del Mac mini (08:40); ver [[Rutinas y cronjobs]].

## Con quién colabora

[[Atlas - Notas]], [[Arvis - El jefe]].

## Límites o reglas

Solo lectura en Agent Desk. Solo avisa si algo falla.

## Chat

Se le habla en su propio chat de Grok Bot.
