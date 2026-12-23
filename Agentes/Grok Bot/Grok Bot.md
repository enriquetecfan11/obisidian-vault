---
title: Grok Bot
tags:
  - agentes
  - grok-bot
  - indice
date_created: 2026-11-03
date_modified: 2026-12-23
status: active
---

# Grok Bot

Índice de los agentes de Grok Bot.

## Agentes

| Agente | Rol | Nota |
|---|---|---|
| Arvis · El jefe | Asistente personal y coordinador | [[Arvis - El jefe]] |
| Nexo · Noticias | Noticias de tecnología, IA, ciencia y actualidad | [[Nexo - Noticias]] |
| Pixel · Experto en Redes | Publicaciones en LinkedIn, X e Instagram | [[Pixel - Experto en Redes]] |
| Atlas · Notas | Conocimiento y segundo cerebro en Obsidian | [[Atlas - Notas]] |
| Darío · Mi diario personal | Diario personal (privado) | [[Darío - Diario personal]] |
| Warren · Inversor en valor | Asesor de inversión en valor | [[Warren - Inversor en valor]] |
| Notis · AgentDesk | Consultas de Agent Desk de solo lectura (la copia de seguridad la hace ahora un script del Mac mini) | [[Notis - AgentDesk]] |
| Booki | Bookmarks de X | [[Booki - Bookmarks de X]] |
| Link · LinkedIn | Analista, editor y copywriter del LinkedIn personal de Kike | [[Link - LinkedIn]] |
| Sirius | Encargado del homelab | [[Sirius - Homelab]] |

## Flujo entre agentes

```mermaid
flowchart LR
  Nexo["Nexo · Noticias"] -->|noticias| Pixel["Pixel · Experto en Redes"]
  Pixel -->|posts| Atlas["Atlas · Notas"]
  Booki["Booki"] -->|bookmarks| Atlas
  Backup["Script de backup de Agent Desk<br/>(Mac mini, 08:40)"] -->|copia diaria| Atlas
  Atlas -->|cron de Orion| Hindsight["Hindsight"]
  Arvis["Arvis · El jefe"] <--> Nexo
  Arvis <--> Pixel
  Arvis <--> Atlas
  Arvis <--> Warren["Warren · Inversor en valor"]
  Arvis <--> Notis["Notis · AgentDesk"]
  Arvis <--> Booki
  Arvis <--> Link["Link · LinkedIn"]
  Arvis <--> Sirius["Sirius · Homelab"]
  Dario["Darío · Diario personal<br/>aislado por privacidad"]
```

Darío queda aislado por privacidad: solo habla con Kike; Arvis puede escribirle, pero no aparece en el flujo de datos con el resto.

## Optimización de consumo (16–23/12/2026)

Estado al 23/12/2026, hora de Madrid. Rutinas actuales: [[Rutinas y cronjobs]].

### Cambios aplicados el 16/12/2026

Se aplicaron sin borrar memoria ni historial:

- **Atlas:** tareas sencillas directamente y un ayudante nuevo por cada tarea independiente (el antiguo acumulaba 1.158 entradas, unos 3,2 MB y 68 encargos); clon local en `/workspace/obsidian-vault` con el índice `/workspace/atlas-tools/index.json`; scripts en `/workspace/atlas-tools/`; un commit por tarea, sin commits vacíos; avisos informativos con prioridad baja y sin confirmaciones innecesarias. Detalle: [[Atlas - Procedimiento del vault#Consumo (desde el 16/12/2026)]].
- **Nexo:** 3 pasadas al día (07:30, 13:00 y 18:00) en lugar de 5.
- **Warren:** 1 pasada diaria entre semana (hacia las 22:30) en lugar de 2.
- **Backup de Agent Desk:** script determinista en el Mac mini, sin modelo; la rutina de Notis quedó en pausa.

### Mediciones de consumo

Solo cuota porcentual, últimos 7 días.

| Medición | Límite semanal | Reparto por agente (cuota de los últimos 7 días) |
|---|---|---|
| Línea base, 16/12 (9–16 dic) | 49,6 % | Nexo 35 %, Atlas 25 %, Arvis 15 %, Link 12 %, Warren 8 %, Notis 3 %, Darío 2 % |
| Revisión, 23/12 a las 10:00 (16–23 dic, antes del reset semanal de las 19:05) | 14,2 % (0 $ bajo demanda) | Nexo 30 %, Arvis 29 %, Warren 25 %, Atlas 12 % (7 % el 16/12; ~5 % desde el 17/12, entre el 20 y el 22), Darío 3 %, Notis 1 % |
| Foto actual, 23/12 a las 22:15 (tras el reset semanal) | Nuevo ciclo al 1,5 % | Últimos 7 días (16–23 dic): Nexo 37 %, Warren 32 %, Atlas 15 % (dom 20: 2 %, mar 22: 5 %, mié 23: 8 %), Sirius 9 %, Darío 5 %, Arvis 2 % |

### Conclusión y pendiente

El ahorro de Atlas parece real. El foco pendiente de revisar es la subida de **Warren**, que ha pasado del 8 % al 25–32 % de la cuota aunque solo se ejecuta una vez al día entre semana.

## Relacionado

- [[Rutinas y cronjobs]]
