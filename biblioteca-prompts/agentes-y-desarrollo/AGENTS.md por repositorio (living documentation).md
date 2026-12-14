---
title: "AGENTS.md por repositorio (living documentation)"
type: prompt
tags:
  - prompt
  - agentes-y-desarrollo
uso: "Prompt para crear un AGENTS.md en cada repositorio del workspace que indique cómo operar y cómo propagar los cambios al segundo cerebro."
fecha: 2026-12-14
date_created: 2026-12-14
date_modified: 2026-12-14
---

## Prompt

````text
# OBJETIVO
Crea un archivo `AGENTS.md` dentro de cada uno de los 3 proyectos del workspace (`Patronus API/AGENTS.md`, `Patronus Front/AGENTS.md` y `Patronus WebSocket/AGENTS.md`) para que cualquier agente que trabaje directamente dentro de un repositorio individual sepa cómo operar, qué documentación local actualizar y cómo propagar los cambios al Segundo Cerebro (`../Patronus-Documentacion/`).

---

# CONTEXTO DEL WORKSPACE
1. **Reglas globales:** Lee primero el `AGENTS.md` de la raíz del workspace (si existe) para no duplicar ni contradecir reglas globales, sino especializarlas para cada repositorio.
2. **Estructura real de `Patronus-Documentacion/`:**
   - `00-MAPA-SISTEMA.md` (índice maestro y punto de entrada)
   - `00-vision-general/` (`arquitectura-general.md`, `glosario.md`)
   - `01-proyectos/` (3 subcarpetas por servicio, cada una con `README.md` y `fuentes-originales/`)
   - `02-referencia/` (`api-http.md`, `eventos.md`, `autenticacion-y-permisos.md`)
   - `03-despliegue/` (`despliegue-global.md`)
   - `04-base-de-datos/` (`README.md`, `tablas.md`, `enums-y-estados.md`, `relacion-con-proyectos.md`, `erd-por-dominio.md`, `.html` y `diagramas/`)
   - `05-hallazgos/` (`contradicciones-y-vacios.md`)
   - `CHANGELOG-CEREBRO.md`

---

# INSTRUCCIONES PARA GENERAR CADA `AGENTS.md`
Antes de escribir cada archivo, inspecciona el `README.md` y la carpeta `Docs/` (`ARCHITECTURE.md`, `REFERENCE.md`, `DEPLOY.md` y demás archivos) de cada proyecto para adaptar las instrucciones a su stack, rutas y responsabilidades reales.

Cada `AGENTS.md` local debe incluir obligatoriamente estas secciones:

1. **Identidad y Rol del Servicio:**
   - Qué hace exactamente este proyecto dentro del ecosistema Patronus, cuál es su stack tecnológico (extraído del código/`README.md`) y qué archivos clave contiene su carpeta `Docs/`.
   - Referencia explícita al `AGENTS.md` raíz (`../AGENTS.md`) y al mapa del Segundo Cerebro (`../Patronus-Documentacion/00-MAPA-SISTEMA.md`).

2. **Protocolo de Inicio de Sesión (Antes de tocar código):**
   - Qué archivos locales (`README.md`, `Docs/...`) y qué archivos del Segundo Cerebro (`../Patronus-Documentacion/00-MAPA-SISTEMA.md`, las últimas entradas de `CHANGELOG-CEREBRO.md` y las carpetas relevantes de `01` a `05`) debe leer el agente según la tarea.

3. **Protocolo de Living Documentation en 2 Fases (Obligatorio al cerrar tarea):**
   - **Fase 1 — Documentación Local (este repo):**
     - Qué archivos actualizar dentro de `Docs/` (`ARCHITECTURE.md`, `REFERENCE.md`, `DEPLOY.md`) y `README.md` según el tipo de cambio (código, configuración, despliegue o contratos).
   - **Fase 2 — Propagación al Segundo Cerebro (`../Patronus-Documentacion/`):**
     - Actualizar `01-proyectos/<este-servicio>/README.md` (sin sobrescribir `fuentes-originales/` salvo indicación explícita).
     - Si se crea, modifica o elimina un **endpoint o contrato**, especificar exactamente qué actualizar en `02-referencia/api-http.md`, `02-referencia/autenticacion-y-permisos.md` y/o `02-referencia/eventos.md` (método, ruta, auth, payloads, códigos de respuesta y consumidores afectados).
     - Si toca **base de datos**, indicar qué revisar/actualizar en `04-base-de-datos/` (`tablas.md`, `enums-y-estados.md`, `relacion-con-proyectos.md`) y señalar si quedan pendientes los diagramas/`.html`.
     - Si toca **despliegue/entorno**, actualizar `03-despliegue/despliegue-global.md`.
     - Si se detectan **contradicciones, vacíos o dudas** entre este repo, otro servicio o la BD, registrarlas en `05-hallazgos/contradicciones-y-vacios.md`.
     - Registrar el cambio en `../Patronus-Documentacion/CHANGELOG-CEREBRO.md`.

4. **Checklist Rápido de Verificación por Tipo de Cambio:**
   - Una tabla compacta (`Tipo de cambio` | `Archivos locales a tocar` | `Archivos en Patronus-Documentacion/ a tocar`) adaptada específicamente a las responsabilidades de ese servicio (por ejemplo: endpoints HTTP y tablas en `Patronus API`; vistas, consumo de API y estados de cliente en `Patronus Front`; canales, salas y eventos en tiempo real en `Patronus WebSocket`).

---

# RESTRICCIONES
- No inventes rutas, stacks, endpoints ni nombres de archivos que no existan en cada proyecto.
- Mantén cada `AGENTS.md` conciso, accionable y fácil de leer por un LLM (sin relleno narrativo).
- Al terminar, muestra un resumen breve con las rutas creadas y cualquier archivo local faltante que hayas detectado en alguno de los 3 repositorios.
````

## Variables

El prompt está escrito para el workspace Patronus. Para reutilizarlo en otro workspace, sustituye estos nombres de proyectos y carpetas (sin cambiar nada más):

- `Patronus API` — repositorio del API / backend.
- `Patronus Front` — repositorio del frontend.
- `Patronus WebSocket` — repositorio del servicio en tiempo real.
- `Patronus-Documentacion/` — carpeta del segundo cerebro (`../Patronus-Documentacion/`).
- `Patronus` (ecosistema) — nombre del sistema al que pertenecen los servicios.
- Si el otro workspace tiene un número de proyectos distinto de 3, ajusta también las menciones a «los 3 proyectos» y «los 3 repositorios».

## Notas

- Es el paso 3 de la serie: primero [[Documentar repositorio (docs y Docker)]] en cada repo, después [[Documentar proyectos (workspace multi-repo)]] para construir el segundo cerebro, y por último este prompt para que cada repo mantenga el segundo cerebro actualizado.
- Ver [[MOC Prompts]].
