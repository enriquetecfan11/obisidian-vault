---
title: "Documentar proyectos (workspace multi-repo)"
type: prompt
tags:
  - prompt
  - agentes-y-desarrollo
uso: "Prompt para consolidar la documentación de varios repositorios de un workspace en un «segundo cerebro» técnico centralizado."
fecha: 2026-12-14
date_created: 2026-12-14
date_modified: 2026-12-14
---

## Prompt

````text
# DOCUMENTAR PROYECTOS

## ROL Y OBJETIVO
Actúa como un Arquitecto de Software y Technical Writer senior. Tu objetivo es construir un "segundo cerebro" técnico, centralizado y navegable dentro de la carpeta `[NOMBRE_CARPETA_DESTINO]` a partir de los diferentes repositorios y recursos existentes en este workspace.

El propósito final es que cualquier desarrollador pueda entender la arquitectura global del sistema, el flujo de datos entre servicios y qué ocurre exactamente en cada componente sin tener que saltar entre múltiples carpetas.

---

### INVENTARIO DEL WORKSPACE
El entorno contiene los siguientes elementos que debes analizar:

1. **Proyectos / Servicios:**
   - `[PROYECTO_1]` (ej. API / Backend)
   - `[PROYECTO_2]` (ej. Frontend / Cliente)
   - `[PROYECTO_3]` (ej. WebSockets / Workers / Microservicios)
   *(Añade o elimina líneas según corresponda)*

2. **Estructura esperada dentro de cada proyecto:**
   - `README.md`: Visión general, propósito y puesta en marcha.
   - `[CARPETA_DOCS]/` (ej. `Docs/` o `docs/`): Documentación técnica. Prioriza los archivos clave (`ARCHITECTURE.md`, `REFERENCE.md`, `DEPLOY.md`), pero revisa el resto de archivos de la carpeta por si contienen contexto relevante.

3. **Recursos adicionales en la raíz (si aplican):**
   - Base de datos: `[ARCHIVO_DB]` (ej. `schema.sql`, `dump.sql`, `prisma/schema.prisma`) -> Contiene la estructura de tablas, relaciones y tipos de datos.
   - Otros archivos: `[OTROS_ARCHIVOS]` (ej. `docker-compose.yml`, `.env.example`, colecciones de Postman/OpenAPI).

---

## TAREAS A REALIZAR

1. **Diseñar la estructura de `[NOMBRE_CARPETA_DESTINO]`:**
   Crea una jerarquía limpia y lógica que combine vistas transversales (sistema completo) con detalles específicos por servicio. Sugerencia base:
   - `00-INDICE-Y-VISION-GENERAL.md` (Mapa del sistema y cómo se comunican los proyectos entre sí).
   - `01-ARQUITECTURA.md` (Flujos de datos, decisiones técnicas y responsabilidades de cada repo).
   - `02-BASE-DE-DATOS.md` (Entidades, relaciones, índices, estados/enums y qué servicio lee/escribe cada tabla).
   - `03-REFERENCIA-Y-CONTRATOS.md` (Endpoints, eventos, payloads, variables de entorno).
   - `04-DESPLIEGUE-Y-OPERACIONES.md` (Requisitos, build, deploy y configuración de entornos).
   - Carpeta `/servicios/` con el desglose específico de cada proyecto (`[PROYECTO_1].md`, `[PROYECTO_2].md`, etc.).

2. **Extraer y consolidar (no solo copiar y pegar):**
   - Sintetiza la información de los `README.md` y de `[CARPETA_DOCS]/` de cada proyecto.
   - Mantén siempre la trazabilidad: indica claramente a qué proyecto pertenece cada regla, endpoint o configuración.
   - Si existe código fuente accesible en el workspace, úsalo para verificar o completar lo que falte en la documentación existente.

3. **Documentar y cruzar la Base de Datos (si aplica):**
   - Analiza `[ARCHIVO_DB]` y documenta tablas, claves primarias/foráneas, restricciones y diccionarios de estados.
   - Cruza esa información con los proyectos para explicar qué servicio consume o modifica cada entidad.

4. **Auditoría de inconsistencias:**
   - Crea una sección o archivo final (`99-AUDITORIA-Y-DUDAS.md`) donde listes contradicciones detectadas entre la documentación antigua, el esquema de base de datos y el código real, así como información crítica que falte.

---

## REGLAS ESTRICTAS
- **Cero invenciones:** Si un dato, flujo o comportamiento no está respaldado por los archivos o el código, márcalo como `[POR DEFINIR / VERIFICAR]` en lugar de asumirlo.
- **Formato uniforme:** Usa Markdown limpio, tablas para comparativas/endpoints/columnas y bloques de código o diagramas sencillos cuando aclaren flujos complejos.
- **Idioma:** Redacta toda la documentación en `[IDIOMA, ej. Español]`, manteniendo los nombres técnicos originales (rutas, tablas, variables, eventos) tal como aparecen en el código.

---

Antes de nada pregunta al usuario cualquier cosa para que pueda hacer todo
````

## Variables

- `[NOMBRE_CARPETA_DESTINO]` — carpeta central donde se construye el «segundo cerebro» técnico.
- `[PROYECTO_1]`, `[PROYECTO_2]`, `[PROYECTO_3]` — proyectos o servicios del workspace que hay que analizar (añadir o quitar líneas según corresponda).
- `[CARPETA_DOCS]` — carpeta de documentación dentro de cada proyecto (ej. `Docs/` o `docs/`).
- `[ARCHIVO_DB]` — archivo de base de datos de la raíz, si aplica (ej. `schema.sql`, `dump.sql`, `prisma/schema.prisma`).
- `[OTROS_ARCHIVOS]` — otros recursos de la raíz, si aplican (ej. `docker-compose.yml`, `.env.example`, colecciones de Postman/OpenAPI).
- `[IDIOMA, ej. Español]` — idioma en el que se redacta la documentación.
- `[POR DEFINIR / VERIFICAR]` — no es una variable a rellenar: es la marca que el prompt pide usar cuando un dato no está respaldado por los archivos o el código.

## Notas

- Este prompt consolida varios repositorios en un único «segundo cerebro» central. Normalmente se usa después de pasar [[Documentar repositorio (docs y Docker)]] por cada repo, para que cada uno tenga ya su `README.md` y su carpeta de documentación (`docs/`).
- Paso 3 de la serie: [[AGENTS.md por repositorio (living documentation)]] crea un `AGENTS.md` en cada repo para que mantenga el segundo cerebro actualizado.
- Ver [[MOC Prompts]].
